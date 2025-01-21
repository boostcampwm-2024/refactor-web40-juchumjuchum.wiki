## 문제 상황

- 현재 코드에서는 StockService 클래스에서 Stock 엔티티에 대한 repository 기능과 UserStock 엔티티에 대한 repository 기능까지 함께 부담하고 있어서 하나의 클래스에 너무 많은 책임이 부여되어 있었습니다.
- 이에 따라 StockServcie에 대한 단위 테스트를 작성할 때도 typeorm 메서드에 대한 mocking이 생각 이상으로 많이 발생하는 문제 있었습니다.
- 또한, StockService의 기능을 파악할 때도 핵심 로직을 파악하기 힘들었습니다.

## StockRepository 분리하기

- 기존에는 StockService에서 담당하고 있던 Stock 테이블에 대한 query 작업을 Repository 계층으로 위임했습니다.

### Before

[backend/src/stock/stock.service.ts]

```tsx
export class StockService {
  constructor(
    private readonly datasource: DataSource,
    @Inject('winston') private readonly logger: Logger,
  ) {}
  
	...
	
	async getTopStocksByViews(limit: number) {
    const rawData = await this.getStocksQuery()
      .orderBy('stock.views', 'DESC')
      .limit(limit)
      .getRawMany();

    return plainToInstance(StocksResponse, rawData);
  }
  
	private getStocksQuery() {
	    return this.datasource
	      .getRepository(Stock)
	      .createQueryBuilder('stock')
	      .leftJoin(
	        'stock_live_data',
	        'stockLiveData',
	        'stock.id = stockLiveData.stock_id',
	      )
	      .leftJoin(
	        'stock_detail',
	        'stockDetail',
	        'stock.id = stockDetail.stock_id',
	      )
	      .select([
	        'stock.id AS id',
	        'stock.name AS name',
	        'stockLiveData.currentPrice AS currentPrice',
	        'stockLiveData.changeRate AS changeRate',
	        'stockLiveData.volume AS volume',
	        'stockDetail.marketCap AS marketCap',
	      ]);
	  }
}
```

### After

[backend/src/stock/stock.service.ts]

```tsx
export class StockService {
  constructor(
    private readonly stockRepository: StockRepository,
    private readonly userStockRepository: UserStockRepository,
    @Inject('winston') private readonly logger: Logger,
  ) {}
  
  ...
  
  async getTopStocksByViews(limit: number) {
    const rawData = await this.stockRepository.findByTopViews(limit);
    return plainToInstance(StocksResponse, rawData);
  }
  
  
```

[backend/src/stock/repository/stock.repository.ts]

```tsx
export class StockRepository {
  constructor(
    @InjectRepository(Stock)
    private readonly stockRepository: Repository<Stock>,
  ) {}
  
  ...
  
  findByTopViews(limit: number) {
    return this.getStocksQuery()
      .orderBy('stock.views', 'DESC')
      .limit(limit)
      .getRawMany();
  }
  
  private getStocksQuery() {
    return this.stockRepository
      .createQueryBuilder('stock')
      .leftJoin(
        'stock_live_data',
        'stockLiveData',
        'stock.id = stockLiveData.stock_id',
      )
      .leftJoin(
        'stock_detail',
        'stockDetail',
        'stock.id = stockDetail.stock_id',
      )
      .select([
        'stock.id AS id',
        'stock.name AS name',
        'stockLiveData.currentPrice AS currentPrice',
        'stockLiveData.changeRate AS changeRate',
        'stockLiveData.volume AS volume',
        'stockDetail.marketCap AS marketCap',
      ]);
  }
}
```

## UserStockRepository 분리하기

- 기존에는 StockService에서 UserStock 테이블에 대한 query 작업도 함께 담당하고 있었는데, 이 책임을 UserStockRepository로 위임했습니다.

### Before

[backend/src/stock/stock.service.ts]

```tsx
export class StockService {
  constructor(
    private readonly datasource: DataSource,
    @Inject('winston') private readonly logger: Logger,
  ) {}
  
  ...
  	
  async getUserStocks(userId?: number) {
    if (!userId) {
      return new UserStocksResponse([]);
    }
    const result = await this.datasource.manager.find(UserStock, {
      where: { user: { id: userId } },
      relations: ['stock'],
    });
    return new UserStocksResponse(result);
  }
  
}
```

### After

[backend/src/stock/stock.service.ts]

```tsx
export class StockService {
  constructor(
    private readonly stockRepository: StockRepository,
    private readonly userStockRepository: UserStockRepository,
    @Inject('winston') private readonly logger: Logger,
  ) {}
  
  ...
  
	async getUserStocks(userId?: number) {
    if (!userId) {
      return new UserStocksResponse([]);
    }
    const result = await this.userStockRepository.findByUserIdWithStock(userId);
    return new UserStocksResponse(result);
  }
```

[backend/src/stock/repository/userStock.repository.ts]

```tsx
export class UserStockRepository {
  constructor(
    @InjectRepository(UserStock)
    private readonly userStockRepository: Repository<UserStock>,
  ) {}
  
  ...
  
  findByUserIdWithStock(userId: number) {
    return this.userStockRepository.find({
      where: {
        user: { id: userId },
      },
      relations: ['stock'],
    });
  }
  
```

## 불필요한 트랜잭션 제거하기

- 트랜잭션은 “더 이상 분할이 불가능한 업무처리의 단위”로 작업들을 한번에 처리해야될 필요성이 있을 때 사용합니다.
- 이때 트랜잭션의 범위를 정말 필요한 부분에만 사용할 수 있도록 최소화 해야합니다.
    - 무분별하게 넓은 범위에 대해 트랜잭션을 설정하게 되면 트랜잭션이 완료될 때까지 커넥션을 계속 가지고 있어 커넥션이 부족해지는 상황이 발생할 수 있기 때문
- 조회성 작업의 경우, 데이터를 변경하지 않으므로 데이터 정합성을 해치지 않는 작업이기 때문에 트랜잭션을 사용하지 않는 것이 좋은데, 현재 StockService에서는 불필요한 트랜잭션이 많이 사용되고 있었습니다.

### isUserStockOwner

- userId가 파라미터로 전달되었는지 확인한 후 단순 조회성 작업 실행
- 이런 상황에서는 트랜잭션 사용 불필요

**Before**

```tsx
async isUserStockOwner(stockId: string, userId?: number) {
    return await this.datasource.transaction(async (manager) => {
      if (!userId) {
        return false;
      }
      return await manager.exists(UserStock, {
        where: {
          user: { id: userId },
          stock: { id: stockId },
        },
      });
    });
  }
```

**After**

```tsx
async isUserStockOwner(stockId: string, userId?: number) {
    if (!userId) {
      return false;
    }
    return this.userStockRepository.exists(userId, stockId);
  }
```

### createUserStock

- stock이 존재하는지 확인 (조회) → 유저가 이미 등록한 stock인지 확인 (조회) → UserStock 테이블에 새로운 레코드 추가 (삽입)
- 중복 체크와 생성 사이에 동시성 문제가 발생할 수 있지만, UserStock 엔티티에 unique 제약조건이 존재하기 때문에 (`@Index('user_stock', ['user', 'stock'], { unique: true })`) 트랜잭션 사용 불필요

**Before**

```tsx
async createUserStock(userId: number, stockId: string) {
    return await this.datasource.transaction(async (manager) => {
      await this.validateStockExists(stockId, manager);
      await this.validateDuplicateUserStock(stockId, userId, manager);
      return await manager.insert(UserStock, {
        user: { id: userId },
        stock: { id: stockId },
      });
    });
  }
```

**After**

```tsx
async createUserStock(userId: number, stockId: string) {
    await this.validateStockExists(stockId);
    await this.validateDuplicateUserStock(stockId, userId);
    return this.userStockRepository.create(userId, stockId);
  }
```

### deleteUserStock

- 특정 userStock이 존재하는지 확인 (조회) → userId가 userStock에 대한 주인인지 검증 → UserStock을 제거 (삭제)
- 소유권 검증과 삭제 사이의 동시성 문제가 있을 수 있지만, UserStock 엔티티에 외래키 제약조건이 존재하기 때문에 (`@ManyToOne(() => User)` & `@ManyToOne(() => Stock)`) 트랜잭션 사용 불필요

**Before**

```tsx
async deleteUserStock(userId: number, stockId: string) {
    await this.datasource.transaction(async (manager) => {
      const userStock = await manager.findOne(UserStock, {
        where: { user: { id: userId }, stock: { id: stockId } },
        relations: ['user'],
      });
      this.validateUserStock(userId, userStock);
      if (userStock) {
        await manager.delete(UserStock, {
          id: userStock.id,
        });
      }
    });
  }
```

**After**

```tsx
async deleteUserStock(userId: number, stockId: string) {
    const userStock = await this.userStockRepository.findByUserIdAndStockId(
      userId,
      stockId,
    );
    this.validateUserStock(userId, userStock);
    await this.userStockRepository.delete(userStock!.id);
  }
```

### increaseView

- 특정 Stock이 존재하는지 확인 (조회) → 해당 Stock 의 view를 1만큼 증가 (수정)
- 만약 increment() 작업 전에 Stock이 삭제되었더라도, 단순히 increment가 실패하고 끝나기 때문에 문제 X

**Before**

```tsx
async increaseView(stockId: string) {
    await this.datasource.transaction(async (manager) => {
      const isExists = await manager.exists(Stock, { where: { id: stockId } });
      if (!isExists) {
        this.logger.warn(`stock not found: ${stockId}`);
        throw new BadRequestException('stock not found');
      }
      return await manager.increment(Stock, { id: stockId }, 'views', 1);
    });
  }
```

**After**

```tsx
async increaseView(stockId: string) {
    const isExists = await this.stockRepository.existsById(stockId);
    if (!isExists) {
      this.logger.warn(`stock not found: ${stockId}`);
      throw new BadRequestException('stock not found');
    }
    return this.stockRepository.increaseView(stockId);
  }
```
