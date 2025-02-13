## 개요

- 현재 NewsSummaryService에서는 try-catch로 잡은 에러를 다시 던지지 않고 null을 반환하는 것을 기본으로 하고 있었습니다.
- 하지만, 이 경우 단일화된 에러 처리 로직이 없고 각 메서드마다 로깅을 관리해줘야 합니다. 또한, 타입 안정성이 떨어진다는 문제가 있었습니다.
- 이러한 문제를 해결하기 위해 NewsSummaryService에서 발생하는 에러에 대한 커스텀 에러 클래스를 만들고, NewsOrchestrationService에서 에러 로깅을 담당하도록 변경하는 것을 목표로 잡았습니다.

## 커스텀 에러 클래스

- 기본 Error 클래스를 상속받는 NewsSummaryException 클래스를 만들고, 해당 클래스를 상속받는 다양한 하위 Exception 클래스들을 만들었습니다.

```tsx
export class NewsSummaryException extends Error {
  private readonly error?: unknown;
  constructor(message: string, error?: unknown) {
    super(message);
    this.error = error;
  }

  getError() {
    return this.error;
  }
}

export class SummaryAPIException extends NewsSummaryException {
  constructor(message: string, error?: unknown) {
    super(`Failed to Summarize News: ${message}`, error);
  }
}

export class SummaryFieldException extends NewsSummaryException {
  constructor(message: string, error?: unknown) {
    super(`Wrong field format from clova response: ${message}`, error);
  }
}

...
```

## NewsSummaryService

- 이후 NewsSummaryService의 메서드들에서 더이성 null을 반환하지 않고, 각 상황별로 적절한 Exception을 던지게 함으로써 타입 안정성을 높였습니다.

[클로바 뉴스 요약 요청 메서드]

```tsx
  async summarizeNews(stockNewsData: CrawlingDataDto) {
    try {
      const clovaResponse = await axios.post(
        this.CLOVA_API_URL,
        {
          ...this.getRequestMessages(stockNewsData),
          ...this.getParameters(),
        },
        {
          headers: this.getHeaders(),
        },
      );

      const summarizedNews = this.validateClovaResponse(clovaResponse);

      return summarizedNews;
    } catch (error) {
      if (axios.isAxiosError(error)) {
        throw new SummaryAPIException(
          `${JSON.stringify(error.response?.data ?? error.message)}`,
          error,
        );
      }
      throw error;
    }
  }
```

[클로바 응답 검증 메서드]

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
        throw new SummaryFieldException(
          `${JSON.stringify(error, null, 2)}`,
          error,
        );
      }
      throw new SummaryJsonException('Invalid JSON', error);
    }
  }
```

## 에러 로깅

- NewsSummaryService에서 발생한 에러를 StockNewsOrchestrationSerive에서 잡아서 로깅하는 형태로 단일화된 에러 로깅을 구현했습니다.

### StockNewsOrhestrationService

```tsx
    ...
    } catch (error) {
      const errorMessage = formatErrorMessage(error, stock.name);
      this.logger.error(errorMessage);
      ...
      
 
```

### 에러 메시지 포맷팅

```tsx
import { NewsSummaryException } from "./newsSummary.error";

export const formatErrorMessage = (error: unknown, stockName: string) => { 
  if (error instanceof NewsSummaryException) {
    return `Error processing news for ${stockName}: ${error.message}`;
  }
 
  return `Unknown Error processing news for ${stockName}: ${String(error)}`;
}
```

## 테스트 코드로 검증하기

- 변경된 에러 처리 로직이 제대로 동작하는지 확인하기 위해 StockNewsSummaryService의 테스트 코드를 수정했습니다.
- 기존에 뉴스 요약에 실패하면 null을 반환하는 것을 검증했다면, 이제는 각 상황별 Exception이 제대로 던져지는지 검증했습니다.

### NewsSummaryService.spec.ts

[SummaryAPIException]

```tsx
test('뉴스 요약 API 요청이 실패하면 SummaryAPIException을 던진다', async () => {
    // given
    const mockClovaRejection = {
      response: {
        data: {
          status: {
            code: '42901',
            message: 'Too many requests - rate exceeded',
          },
        },
      },
    };
    mockAxios.post.mockRejectedValue(mockClovaRejection);
    jest.spyOn(axios, 'isAxiosError').mockReturnValue(true);

    // when & then
    await expect(
      newsSummaryService.summarizeNews(mockCrwalingData),
    ).rejects.toThrow(SummaryAPIException);
  });
});
```

[SummaryFieldException]

```tsx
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
  '클로바 뉴스 요약의 필수 필드 중 %s 가 없는 경우 SummaryFieldException을 던진다',
  async (_, responseContent) => {
    // given
    const textContent = JSON.stringify(responseContent);
    const mockClovaResponse = createMockClovaResponse(textContent);
    mockAxios.post.mockResolvedValue(mockClovaResponse);

    // when & then
    await expect(
      newsSummaryService.summarizeNews(mockCrwalingData),
    ).rejects.toThrow(SummaryFieldException);
  },
);
```

### 결과
![테스트 결과](https://github.com/user-attachments/assets/ae127705-a63a-41fb-a833-c511dc8c9d69)
