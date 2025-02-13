# AI 기반 주식 뉴스 처리 시스템의 안정성 개선

## 1. 초기 문제점

### 1.1 데이터 불일치
- 클로바 응답시 stock_id와 stock_name이 비어있는 현상 발생
- 이로인해 db insert에서 에러 발생
![Image](https://github.com/user-attachments/assets/58561b9d-ac76-4228-a622-9de242313d5a)
![Image](https://github.com/user-attachments/assets/4e29dc4b-7430-47d2-a541-78f986e4228a)
```typescript
// 문제: stock_id, stock_name이 비어있는 현상
let summarizedData = await this.newsSummaryService.summarizeNews({
  ...stockNewsData
}); // ID와 name 정보 누락
```

### 2.2 promise.all을 이용한 병렬처리시 too many requests error
- 클로바 ai에 대량의 요청을 동시에 보내면 too many requests 에러 발생
```typescript
const results = await Promise.allSettled(
  this.STOCK_INFO.map(stock => this.processStockNews(stock))
);
```

## 2. 개선 과정

### 2.1 데이터 구조 개선
- stock_id, stock_name는 클로바 ai에 의존하지 않아도 되는값
- 미리 상수화 하여 사용
```typescript
private readonly STOCK_INFO = [
  { id: '005930', name: '삼성전자' },
  { id: '000660', name: 'SK하이닉스' }
] as const;
```
- db에 저장전 명시적으로 필드 삽입
```typescript
const finalSummarizedData = {
        ...rawSummarizedData,
        stock_id: stock.id,
        stock_name: stock.name,
      };
```

### 2.2 처리 방식 개선
```typescript
// for... of 순차처리 적용
for (const stock of this.STOCK_INFO) {
  const result = await this.processStockNews(stock);
  results.push(result);
  //다음 종목 처리 전 대기(3초)
  await new Promise(resolve => setTimeout(resolve, this.PROCESS_DELAY)); 
```

### 2.3 재시도 로직 구현
```typescript
catch (error) {
  const errorMessage = formatErrorMessage(error, stock.name);
  this.logger.error(errorMessage);

  if (retryCount < this.MAX_RETRIES) {
    const delay = this.getRetryDelay();
    this.logger.info(`Retrying ${stock.name} in ${delay/1000}s... (${retryCount + 1}/${this.MAX_RETRIES})`);
    await new Promise(resolve => setTimeout(resolve, delay));
    return this.processStockNews(stock, retryCount + 1);
  }

  return { success: false, stock };
```

## 3. 처리 결과

### 3.1 성공 케이스
- SK하이닉스, LG에너지솔루션 등 9개 종목 성공
- 평균 처리 시간: 20초 내외

### 4.2 실패 케이스
- 삼성전자: Text too long 에러
- 재시도 3회 후 최종 실패

## 4. 향후 개선점

1. **에러 알림**
    - 슬랙 알림 통합
    - 모니터링 대시보드 연동

2. **데이터 최적화**
    - 뉴스 데이터 크기 제한
    - 토큰 갯수 확인후 기사를 1개씩 제거하는 방법 고려

이 개선을 통해 처리 성공률이 90% 이상으로 향상되었습니다.