# 개요

- 인공지능 리팩토링 기획 결과 뉴스 요약 서비스를 도입하기로 결정했습니다.
    - [기획안](https://github.com/boostcampwm-2024/refactor-web40-juchumjuchum/wiki/%EB%89%B4%EC%8A%A4-%EC%9A%94%EC%95%BD-AI-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B8%B0%ED%9A%8D%EC%95%88)
- 뉴스 요약 서비스를 도입하기 위해 다음과 같을 flow로 설계를 진행했습니다.

### 전체적인 Flow

1. 네이버 뉴스 크롤링
    - 네이버 뉴스 검색 API 이용
    - 네이버 기사만 크롤링해서 파싱
2. 파싱된 뉴스 데이터를 기반으로 Hyperclova X에게 요약 요청
    - 입력, 출력 데이터 형식 지정
    - json 형태로 응답 받기
3. 응답받은 요약 데이터를 종목에 따라 db에 저장
4. 이후 사용자 요청이 들어오면 db에서 해당 종목의 뉴스 요약 정보를 조회

### 작업 내용

- 이후 3명의 팀원이 flow의 한단계씩을 맡아서 진행하기로 했고, 저는 Hyperclova X에게 요약 요청을 보내는 작업을 맡게 되었습니다.

# 파싱된 데이터를 기반으로 클로바 API 연동하기

- 뉴스 크롤링과 파싱과정이 전부 완료되었다는 가정하에 작업을 진행했습니다.
- 다음과 같은 입출력 형식을 지정했습니다.

### 입력 데이터 형식

```json
{
  "stock_name": "종목 이름",
  "news": [
    {
      "date": "기사 날짜1",
      "title": "기사 제목1",
      "content": "기사 내용1",
      "url": "기사 링크1"
    },
    {
      "date": "기사 날짜2",
      "title": "기사 제목2",
      "content": "기사 내용2",
      "url": "기사 링크2"
    },
    ...
  ]
}
```

### 출력 데이터 형식

```json
{
    "stock_id": "종목 번호", 
    "stock_name": "종목 이름",
    "link": "기사 링크들",
    "title": "요약 타이틀",
    "summary": "요약 내용",
    "positive_content" : "긍정적 측면",
    "negative_content" : "부정적 측면",
}
```

## 프롬프트 작성하기

### 기존 프롬프트

- 뉴스 기사 전문을 주었을 때 전체적인 뉴스 요약과 긍정적인 측면과 부정적인 측면을 정리해서 응답하도록 설계

```
당신은 AI 기반 주식 분석 전문가입니다. 아래에 제공되는 뉴스 기사 내용을 분석하여, 다음 항목들을 작성해 주세요.

1. **뉴스 요약:**  
   - 뉴스 기사 전체의 주요 내용을 간략하고 명확하게 요약합니다.
   - 핵심 사건, 인물, 기업, 그리고 중요한 통계나 수치 등이 있다면 포함해 주세요.

2. **긍정적 측면:**  
   - 뉴스 기사에서 언급된 기업, 산업, 혹은 경제 상황 중 긍정적 영향을 줄 수 있는 요소들을 나열하고 간략히 설명합니다.
	 - 기사에서 긍적적인 내용이 없다면, 긍정적 내용을 찾을 수 없다고 출력합니다.
   - 예: 성장 가능성, 혁신적인 기술 도입, 시장 확장 등.

3. **부정적 측면:**  
   - 기사 내용 중 위험 요소, 부정적 영향 요인, 혹은 불확실성을 증대시킬 수 있는 요소들을 식별하고 설명합니다.
	 - 기사에서 부정적인 내용이 없다면, 부정적 내용을 찾을 수 없다고 출력합니다.
   - 예: 법적 문제, 경기 침체 우려, 경쟁 심화 등.

**뉴스 기사 내용:**  
[여기에 뉴스 기사 전문을 삽입합니다.]

분석 결과를 다음과 같은 형식으로 출력해 주세요:

- **뉴스 요약:**  
  - [요약 내용]

- **긍정적 측면:**  
  1. [긍정적 요인 1]: [설명]  
  2. [긍정적 요인 2]: [설명]  
  ...  

- **부정적 측면:**  
  1. [부정적 요인 1]: [설명]  
  2. [부정적 요인 2]: [설명]  
  ...
```

### 변경된 프롬프트

- 입력 데이터 형식과 출력 데이터 형식이 변했기 때문에 이를 반영해 주었습니다.

```
당신은 AI 기반 주식 분석 전문가입니다. 아래에 제공되는 JSON 형식의 뉴스 데이터를 분석하여, 종합적인 분석 결과를 도출해 주세요.

입력 데이터는 다음과 같은 JSON 형식으로 제공됩니다:
{
  "stock_name": "종목 이름",
  "news": [
    {
      "date": "기사 날짜",
      "title": "기사 제목",
      "content": "기사 내용",
      "url": "기사 링크"
    },
    ...
  ]
}

분석해야 할 항목은 다음과 같습니다:

1. **종목 정보:**
   - stock_name을 기반으로 해당 종목의 stock_id를 찾아 포함
   - 제공된 모든 뉴스의 url을 쉼표로 구분하여 link 필드에 포함

2. **종합 분석:**
   - title: 전체 뉴스 내용을 관통하는 핵심 주제나 이슈를 간단한 제목으로 작성
   - summary: 모든 뉴스 기사의 주요 내용을 종합적으로 요약하여 작성 (400자 내외)

3. **영향 분석:**
   - positive_content: 기업, 산업, 경제에 긍정적 영향을 줄 수 있는 요소들을 분석하여 작성
   - negative_content: 위험 요소나 부정적 영향을 줄 수 있는 요소들을 분석하여 작성

출력은 다음과 같은 JSON 형식으로 제공해야 합니다:
{
  "stock_id": "종목 번호",
  "stock_name": "종목 이름",
  "link": "기사 링크들",
  "title": "요약 타이틀",
  "summary": "요약 내용",
  "positive_content": "긍정적 측면",
  "negative_content": "부정적 측면"
}

분석 시 주의사항:
1. 모든 뉴스 기사의 내용을 종합적으로 고려하여 분석합니다.
2. 긍정적/부정적 내용이 없는 경우 "해당사항 없음"으로 작성합니다.
3. 요약과 분석은 객관적이고 사실에 기반하여 작성합니다.
4. 특정 종목의 stock_id를 모르는 경우 빈 문자열("")을 반환합니다.
```

## API 연동하기

### 테스트 앱 만들기

- Clova Studio의 기본 테스트 앱

![playground 테스트 앱 만들기](https://github.com/user-attachments/assets/a56f9680-f0fc-4224-b090-237e29f0f24f)

- nestjs에서 axios를 활용하여 요청을 보낼 수 있도록 변경해 주었습니다.

```tsx
  async summarizeNews() {
    try {
      const clovaResponse = await axios.post(
        this.API_URL,
        {
          messages: [
            {
              role: 'system',
              content: this.getSystemPrompt(),
            },
            {
              role: 'user',
              content: this.getUserPrompt(),
            },
          ],
          ...this.getParameters(),
        },
        {
          headers: this.getHeaders(),
        },
      );

      const content = clovaResponse.data.result.message.content;
      return content;
    } catch (error) {
      if (axios.isAxiosError(error)) {
        this.logger.error(
          `Failed to summarize news: status=${error.response?.status}, data=${error.response?.data}`,
        );
      } else {
        this.logger.error('Unknown Error', error);
      }
    }
  }
```

## 결과

![axios 성공 content only 2](https://github.com/user-attachments/assets/967254ee-ddcb-4b26-a3d7-ca54ce00a7c6)

---

# API 연동 중에 발생한 문제들

## 1. 401 unauthorized 에러

### 문제 상황

- curl로 작성된 기본 테스트 앱 코드를 타입스크립트로 변환하면서 모든 데이터를 동일하게 넣어주었는데 401 에러가 발생했습니다.

![axios error 401](https://github.com/user-attachments/assets/a45453c3-cc1d-4840-b7ac-d66da2ddf50c)

- 하지만 코드를 사용하지 않고 postman을 이용해서 수동으로 테스트 하는 경우 응답이 정상적으로 오는 것을 확인할 수 있었습니다.

![postman 성공](https://github.com/user-attachments/assets/d8259172-50c9-4185-9194-410aba240470)

### 문제 원인

- axios를 이용하여 post 요청을 보내고 있었는데, 함수 시그니처에 맞지 않는 형태로 헤더 정보를 넣어주고 있어서 발생한 문제였습니다.

[기존 코드]

```tsx
async summarizeNews() {
  try {
    const clovaResponse = await axios.post(
	    this.API_URL, 
      {
        headers: {
          Authorization: `Bearer ${this.API_KEY}`,
          'X-NCP-CLOVASTUDIO-REQUEST-ID': '052b46d1585c4afbb50adf044d73b16c',
          'Content-Type': 'application/json',
          Accept: 'text/event-stream',
        },
        data: {
          messages: [
            {
              role: 'system',
              content: this.getSystemPrompt(),
            },
            {
              role: 'user',
              content: this.getUserPrompt(),
            },
          ],
          ...this.getParameters(),
        },
      });

      console.log(clovaResponse.data);
      return clovaResponse.data;
    }
    ...
  }
```

[post 메서드 타입]

```tsx
export class Axios {
...
  post<T = any, R = AxiosResponse<T>, D = any>(url: string, data?: D, config?: AxiosRequestConfig<D>): Promise<R>;
...
}
```

### 문제 해결

- data를 먼저 넣어주고 이후에 header 정보를 넣어주는 형태로 해결할 수 있었습니다.

```tsx
const clovaResponse = await axios.post(
    this.API_URL,
    {
      messages: [
        {
          role: 'system',
          content: this.getSystemPrompt(),
        },
        {
          role: 'user',
          content: this.getUserPrompt(),
        },
      ],
      ...this.getParameters(),
    },
    {
      headers: {
			    Authorization: `Bearer ${this.API_KEY}`,
          'X-NCP-CLOVASTUDIO-REQUEST-ID': '052b46d1585c4afbb50adf044d73b16c',
          'Content-Type': 'application/json',
      }
    },
  );
```

![axios 성공 2](https://github.com/user-attachments/assets/bcc4158a-6502-4800-8b55-f2a7748936fe)

## 2. Accept 필드에 따른 응답 변화

### 문제 상황

- 기본 제공되는 테스트 앱 코드의 경우 `Accept: text/event-stream` 필드를 사용하고 있었는데, 이 경우 응답이 stream 형태로 오게되어 응답이 복잡해지는 것을 확인했습니다.

![axios event stream을 사용하는 경우2](https://github.com/user-attachments/assets/91b9c45e-f0fe-4a3f-9667-47b727a882e8)

### 문제 해결

- Clova Studio의 chat completions 에 대한 API 가이드를 확인해본 결과 응답이 기본적으로 JSON형태로 반환되고, stream 형식은 따로 필요한 경우에만 설정해주면 되는 것을 확인했습니다.
    - https://api.ncloud-docs.com/docs/clovastudio-chatcompletions#%EC%9A%94%EC%B2%AD-%ED%97%A4%EB%8D%94

  ![clova studio accept 명세](https://github.com/user-attachments/assets/ebe799d3-e9f7-4e85-ba60-eb4d91260687)


- 이를 참고하여 기존에 지정해 주었던 Accept 필드 값을 없앰으로써 일관된 JSON 형태로 응답을 받아올 수 있게 되었습니다.

[기존 헤더]

```tsx
headers: {
    Authorization: `Bearer ${this.API_KEY}`,
    'Content-Type': 'application/json',
    Accept: 'text/event-stream',
}
```

[변경된 헤더]
```tsx
headers: {
    Authorization: `Bearer ${this.API_KEY}`,
    'Content-Type': 'application/json',
}
```
