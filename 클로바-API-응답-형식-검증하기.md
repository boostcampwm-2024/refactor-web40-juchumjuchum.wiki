## 개요

- 프롬프트 엔지니어링을 통해서 일차적으로 원하는 형태로 Clova 뉴스 요약 데이터를 받아올 수 있었지만, 항상 일정한 형식으로 온다는 보장이 없기 때문에 검증하는 로직을 추가할 필요성이 있었습니다.
- JSON 형식에 대한 검증은 이미 이루어지고 있었지만, 각 필드 key값에 대한 검증이 이루어지지 않고 있었습니다.
- 주요 검증 내용

    - JSON 데이터 안의 필드 key값들이 우리가 지정한 값과 일치하는지

## 원하는 응답 형태

```
{
  "stock_id": "035720",
  "stock_name": "카카오",
  "link": "http://example1.com, http://example2.com",
  "title": "카카오 실적 발표",
  "summary": "실적 내용 요약...",
  "positive_content": "긍정적 내용...",
  "negative_content": "해당사항 없음"
}
```

## 필드값 검증 로직 추가

- CreateStockNewsDto를 활용해서, 클로바로부터 받은 응답 객체를 CreateStockNewsDto 클래스 인스턴스로 변환하는 과정을 추가했습니다.

```tsx
private async validateClovaResponse(response: any) {
  try {
    const content = response.data.result.message.content;
    this.logger.info(`Summarized news: ${content}`);

    const parsedContent = JSON.parse(content);
    const fixedContent = this.fixFieldNames(parsedContent);

    const summarizedNews = plainToInstance(CreateStockNewsDto, fixedContent);
    await validateOrReject(summarizedNews);

    return summarizedNews;
  } catch (error) {
    if (Array.isArray(error)) {
      this.logger.error(
        `Wrong field format from clova response: ${JSON.stringify(error, null, 2)}`,
      );
    } else {
      this.logger.error('Failed to parse clova response', error);
    }
    return null;
  }
}
```

## 잘못된 응답 테스트하기

- 응답 형식이 잘못되는 경우를 잡을 수 있는지 테스트하기 위해 프롬프트를 수정했습니다.

### 잘못 작성된 프롬프트

- 응답 필드 key값들 중에서 `positive_content`와 `negative_content`를 `positive_contents` 와 `negative_contents` 로 변경하여 테스트 했습니다.

```tsx
...
    [응답 예시]
    {
      ...
      "positive_contents": "긍정적 내용...",
      "negative_contens": "해당사항 없음"
    }
```

### 실제 테스트 결과

- 다음과 같이 try-catch에서 잘 잡히는 것을 확인할 수 있었습니다.

![테스트용 응답 형식 에러 1](https://github.com/user-attachments/assets/96a1b2b2-16cb-4a40-99bf-6d643fa1e667)

## 테스트 코드 작성하기

- 매 상황별 테스트를 실제로 할 수는 없기 때문에 테스트 코드를 작성하게 되었습니다.
- 클로바 뉴스 요약이 성공하는 경우와 실패하는 경우, 그리고 토큰 계산 로직에 대한 테스트 코드를 작성했습니다.
    - 뉴스 요약 성공
        - 클로바가 정상적인 형식의 데이터를 응답하는 경우
        - stock_id, stock_name 필드명이 stockId, stockName으로 대체된 경우
    - 뉴스 요약 실패
        - 클로바 응답에 필수 필드가 없는 경우
    - 토큰 계산
        - 토큰 계산 클로바 응답에 있는 count 필드를 잘 계산하는지 확인

### 뉴스 요약 실패 테스트 코드

```tsx
  describe('클로바 뉴스 요약 실패', () => {
    // 클로바 응답 content 예시
    const contentExample = {
      stock_id: '005930',
      stock_name: '삼성전자',
      link: 'http://example1.com',
      title: '삼성전자 실적 호조',
      summary: '실적이 좋습니다',
      positive_content: '긍정적입니다',
      negative_content: '해당사항 없음',
    };

    test.each([
      ['stock_id', { ...contentExample, stock_id: undefined }],
      ['stock_name', { ...contentExample, stock_name: undefined }],
      ['link', { ...contentExample, link: undefined }],
      ['title', { ...contentExample, title: undefined }],
      ['summary', { ...contentExample, summary: undefined }],
      ['positive_content', { ...contentExample, positive_content: undefined }],
      ['negative_content', { ...contentExample, negative_content: undefined }],
    ])(
      '클로바 뉴스 요약의 필수 필드 중 %s 가 없는 경우 null을 반환한다',
      async (_, responseContent) => {
        // given
        const textContent = JSON.stringify(responseContent);
        const mockClovaResponse = createMockClovaResponse(textContent);
        mockAxios.post.mockResolvedValue(mockClovaResponse);

        // when
        const result = await newsSummaryService.summarizeNews(mockCrwalingData);

        // then
        expect(result).toBeNull();
        expect(mockLogger.error).toHaveBeenCalled();
      },
    );
```

### 결과

![newsSummaryTest](https://github.com/user-attachments/assets/b871516f-36b1-45f6-b290-b994e4a1c623)

### 커버리지

![newsSummaryTest - 커버리지](https://github.com/user-attachments/assets/766ac12f-f280-482d-b74b-895ce342f00a)
