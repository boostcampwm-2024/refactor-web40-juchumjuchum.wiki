# 주식 조회수 기반 TOP N 쿼리 성능 개선 문서

## 1. 문제 상황

### 1.1 문제가 된 API

- Endpoint: GET /api/stock/top?limit=5&sortBy=views
- 기능: 조회수 기준 상위 N개 주식 정보 조회
- 응답시간: 10ms

### 1.2 기존 쿼리

```sql
SELECT
  stock.stock_id AS id,
  stock.stock_name AS name,
  stockLiveData.current_price AS currentPrice,
  stockLiveData.change_rate AS changeRate,
  stockLiveData.volume AS volume,
  stockDetail.market_cap AS marketCap
FROM stock
LEFT JOIN stock_live_data stockLiveData ON stock.stock_id = stockLiveData.stock_id
LEFT JOIN stock_detail stockDetail ON stock.stock_id = stockDetail.stock_id
ORDER BY stock.views DESC
LIMIT 5

```

### 1.3 실제 데이터 예시

### stock 테이블 (3,893개 행)

```
stock_id    stock_name             views    is_trading
--------------------------------------------------------
379810      KODEX 나스닥100TR      1500     true
000020      동화약품               1200     true
000040      KR모터스               800      true
000050      경방                   600      true
005930      삼성전자               500      true
...         ...                    ...      ...

```

### stock_live_data 테이블

```
stock_id    current_price    change_rate    volume
--------------------------------------------------
379810      20425           0.25           1455289
000020      6370           -0.62           41412
000040      453            -1.74           141354
000050      8200           0.12            52000
005930      70900          1.28           8521445

```

### stock_detail 테이블

```
stock_id    market_cap
-----------------------
379810      17486
000020      1779
000040      272
000050      820
005930      424568

```

### 1.4 실행 계획 분석 (AS-IS)

```
1 SIMPLE stock          ALL   -        -        -      3893  100.00 Using filesort
1 SIMPLE stockLiveData  eq_ref REL_4e0 REL_4e0 1023   1     100.00
1 SIMPLE stockDetail    eq_ref REL_48c REL_48c 1023   1     100.00

```

### 1.5 성능 문제 상세

1. stock 테이블 전체 스캔
    - 3,893개 행을 모두 읽음
    - 각 행의 크기: ~ 100bytes
    - 총 읽는 데이터: ~ 389.3KB
2. 메모리 정렬 작업
    - 3,893개 행을 메모리에 저장
    - views 기준으로 정렬
    - 정렬 후 상위 5개만 사용
3. Query Cost: 3148.22

## 2. 원인 분석

### 2.1 엔티티 구조

```tsx
@Entity()
export class Stock {
  @PrimaryColumn({ name: 'stock_id' })
  id: string;

  @Column({ default: 0 })
  views: number = 0;  // 인덱스 없음

  // ... 다른 필드들
}

```

### 2.2 문제점 상세 분석

실제 데이터로 보는 문제점:

```
1. views=1500인 행을 찾기 위해:
   - 379810 행 읽기
   - 000020 행 읽기
   - ...
   - 전체 3,893개 행을 모두 읽어야 함

2. 정렬 시:
   views       stock_id
   1500    ->  379810    ↑
   1200    ->  000020    | 메모리에서
   800     ->  000040    | 정렬
   600     ->  000050    |
   500     ->  005930    ↓

```

## 3. 개선 방안

### 3.1 인덱스 추가

```sql
ALTER TABLE stock ADD INDEX idx_stock_views (views DESC);

```

### 3.2 개선된 실행 계획 (TO-BE)

```
1 SIMPLE stock          index  idx_stock_views idx_stock_views - 45    100.00 Backward index scan
1 SIMPLE stockLiveData  eq_ref REL_4e0        REL_4e0        1023 1   100.00
1 SIMPLE stockDetail    eq_ref REL_48c        REL_48c        1023 1   100.00

```

### 3.3 개선된 데이터 접근 방식

```
1. 인덱스를 통한 직접 접근:
   views(DESC)  ->  stock_id
   1500         ->  379810
   1200         ->  000020
   800          ->  000040
   600          ->  000050
   500          ->  005930

2. 인덱스에서 바로 정렬된 결과:
   - 추가 정렬 작업 없음
   - 상위 5개만 읽음

```

## 4. 개선 결과

### 4.1 실제 데이터로 보는 개선 효과

### AS-IS 처리 과정

```
1. 전체 데이터 읽기:
   - 3,893개 행 전체 스캔
   - "379810", "000020", ... 등 모든 데이터 읽음

2. 메모리 정렬:
   1500 - 379810
   1200 - 000020
   800  - 000040
   ...

3. JOIN 처리:
   379810 -> stockLiveData 조회 -> stockDetail 조회
   000020 -> stockLiveData 조회 -> stockDetail 조회
   ...

```

### TO-BE 처리 과정

```
1. 인덱스 스캔:
   - views 인덱스에서 상위 5개만 읽음
   [1500 - 379810]
   [1200 - 000020]
   [800  - 000040]
   [600  - 000050]
   [500  - 005930]

2. JOIN 처리 (변동 없음):
   379810 -> stockLiveData 조회 -> stockDetail 조회
   000020 -> stockLiveData 조회 -> stockDetail 조회
   ...

```

### 4.2 성능 개선 수치

1. 데이터 읽기: 3,893 rows → 45 rows (98.8% 감소)
2. 메모리 사용: 389.3KB → 4.5KB (98.8% 감소)
3. Query Cost: 3148.22 → 크게 감소

### 4.3 수치 계산 설명

1. **3,893 rows → 45 rows (98.8% 감소)**

```
감소율 = (원래 값 - 개선 값) / 원래 값 * 100
      = (3,893 - 45) / 3,893 * 100
      = 3,848 / 3,893 * 100
      = 0.988 * 100
      = 98.8%
```

1. **메모리 사용: 389.3KB → 4.5KB**

```
# 각 행의 예상 크기 계산
stock_id (VARCHAR): 8 bytes
stock_name (VARCHAR): ~30 bytes
views (INT): 4 bytes
기타 메타데이터: ~58 bytes
-------------
총 행 크기: ~100 bytes

이전 메모리 = 3,893 rows * 100 bytes
           = 389,300 bytes
           ≈ 389.3KB

개선 후 = 45 rows * 100 bytes
        = 4,500 bytes
        ≈ 4.5KB

```

1. **인덱스 크기 계산**

## 5. 결론 및 교훈

### 5.1 핵심 개선 포인트

1. 인덱스 활용: views 컬럼에 인덱스 추가
2. 정렬 최적화: 인덱스를 통한 자동 정렬
3. 데이터 접근 최적화: 필요한 데이터만 접근

### 5.2 실제 적용시 고려사항

1. 인덱스 크기
    - 각 인덱스 엔트리: stock_id(8bytes) + views(4bytes)
    - 전체 인덱스 크기: 약 12bytes * 3,893 = 46.7KB
2. 쓰기 작업 영향
    - views 업데이트마다 인덱스 갱신 필요
    - 인덱스 크기가 작아 부담 적음