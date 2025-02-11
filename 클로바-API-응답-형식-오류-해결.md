## 개요

- 인공지능 리팩토링 1주차에 "**뉴스 요약 AI 서비스**"를 기획하게 되었습니다.
- 현재 프로젝트에서는 KOSPI/KOSDAQ에 상장된 종목들에 대한 정보를 제공하고 있고, 이 중에서 시가총액 상위 10개 종목에 대한 뉴스 요약 데이터를 제공하려고 하고 있습니다.
- 1주차 데모 때 아직 해결하지 못한 이슈가 있었는데, 바로 **Clova가 제공하는 뉴스 요약 응답 형식이 일정하지 않다는 문제**였습니다.
    - 잘못된 응답 예시
        - 응답 필드의 key값이 stock_id, stock_name 이 아닌 stockId, stockName으로 오는 경우
        - link 필들의 value값이 문자열 형태가 아닌 배열 형태로 오는 경우

- 이에 따라 **Clova 뉴스 요약 응답을 원하는 형태로 받을 수 있게 하는 것**을 2주차 주요 목표로 잡게 되었습니다.

### 의도한 응답 형식
```
{
    stock_id: '005930',
    stock_name: '삼성전자',
    link: 'http://example1.com,http://example2.com',
    title: '삼성전자 실적 호조',
    summary: '실적이 좋습니다',
    positive_content: '긍정적입니다',
    negative_content: '해당사항 없음',
}
```

### 실제 응답 형식
```
{
    stockId: '005930',
    stockName: '삼성전자',
    link: 'http://example1.com,http://example2.com',  // 또는 ['http://example1.com','http://example2.com']
    title: '삼성전자 실적 호조',
    summary: '실적이 좋습니다',
    positive_content: '긍정적입니다',
    negative_content: '해당사항 없음',
}
```

# 클로바 API 응답 형식 오류 해결 1일차

## 문제 상황

- Clova API의 응답이 원하는 형태로 오지 않는 상황

### 기존 프롬프트 내용

```
당신은 AI 기반 주식 분석 전문가입니다. 입력으로 주어지는 JSON 형식의 뉴스 데이터를 분석하여, JSON 형식으로 종합적인 분석 결과를 도출해 주세요.

[입력 형식]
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

[출력 형식]
{
  "stock_id": "종목 번호",
  "stock_name": "종목 이름",
  "link": "기사 링크들",
  "title": "요약 타이틀",
  "summary": "요약 내용",
  "positive_content": "긍정적 측면",
  "negative_content": "부정적 측면"
}

[분석 지침]
분석해야 할 항목은 다음과 같습니다:

1. **종목 정보:**
   - stock_name을 기반으로 해당 종목의 stock_id를 찾아 포함
   - 제공된 모든 뉴스의 url을 쉼표로 구분하여 link 필드에 포함

2. **종합 분석:**
   - title: 전체 뉴스 내용을 관통하는 핵심 주제나 이슈를 간단한 제목으로 작성
   - summary: 모든 뉴스 기사의 주요 내용을 종합적으로 요약하여 작성

3. **영향 분석:**
   - positive_content: 기업, 산업, 경제에 긍정적 영향을 줄 수 있는 요소들을 분석하여 작성
   - negative_content: 위험 요소나 부정적 영향을 줄 수 있는 요소들을 분석하여 작성

[제약 사항]
1. 모든 뉴스 기사의 내용을 종합적으로 고려하여 분석합니다.
2. positive_content 와 negative_content 내용이 없는 경우 "해당사항 없음"으로 작성합니다.
3. 요약과 분석은 객관적이고 사실에 기반하여 작성합니다.
4. 특정 종목의 stock_id를 모르는 경우 빈 문자열("")을 반환합니다.
5. 반드시 JSON 형식으로 응답합니다.

```

### 응답 결과

- 응답 형식은 JSON
- stock_id 와 stock_name 필드의 키값이 stockId 와 stockName 으로 변경되어서 전달되고 있습니다.

  ![클로바 잘못된 응답 형식](https://github.com/user-attachments/assets/60fd1102-922c-4c9a-9b1a-6bc63ca059bd)

## 문제 해결 시도 1

- Clova Studio에도 openai의 chatGPT 처럼 응답 형식과 필드 키값을 지정해줄 수 있는 방법이 있는지 조사해보았지만, 원하는 정보를 찾을 수 없었습니다…

## 문제 해결 시도 2

- Clova Studio에서 프롬프트 엔지니어링을 통해 원하는 결과를 받아올 수 있는지 시도해보았습니다.
- zero-shot → few-shot
    - 기존 프롬프트의 경우 입출력 형식을 지정해주었지만, 응답 결과 예시는 없었어서 이를 추가해보았습니다.

### 변경된 프롬프트 구조

```
당신은 AI 기반 주식 분석 전문가입니다. 입력으로 주어지는 JSON 형식의 뉴스 데이터를 분석하여, JSON 형식으로 종합적인 분석 결과를 도출해 주세요.

[입력 형식]
...(이전과 동일)

[출력 형식]
...(이전과 동일)

[분석 지침]
...(이전과 동일)

[제약 사항]
...(이전과 동일)

[출력 예시]
JSON 형태로 예시 결과 추가

```

### 출력 예시 추가해보기

- 테스트
    - 새롭게 요약된 내용을 “출력 예시”로 포함시켜서 요청했습니다.
        
        ```
        [출력 예시]
        {
        	"stock_id":"005930",
        	"stock_name":"삼성전자",
        	"link":"https://n.news.naver.com/mnews/article/003/0013056587?sid=100,https://n.news.naver.com/mnews/article/057/0001870889?sid=100,https://n.news.naver.com/mnews/article/001/0015201924?sid=101,https://n.news.naver.com/mnews/article/082/0001310979?sid=101,https://n.news.naver.com/mnews/article/421/0008065739?sid=101,https://n.news.naver.com/mnews/article/215/0001197920?sid=101,https://n.news.naver.com/mnews/article/241/0003412482?sid=105,https://n.news.naver.com/mnews/article/016/0002426388?sid=105,https://n.news.naver.com/mnews/article/018/0005939871?sid=101",
        	"title":"삼성전자, 북미 최대 공조 전시회 참가 및 모듈러 건축 시장 진출",
        	"summary":"삼성전자가 2월 10일부터 12일까지 미국 플로리다주 올랜도에서 열리는 북미 최대 공조 전시회 ‘AHR 엑스포’에 참가해 고효율 하이브리드 인버터 실외기 ‘하이렉스 R454B’와 가정용 히트펌프 ‘EHS’, 고효율 시스템에어컨 R32 ‘DVM’ 라인업 등 다양한 가정용·상업용 공조 솔루션을 선보였다. 또한, 삼성전자는 모듈러 건축물 제작 회사인 유창이앤씨와 손잡고 AI 스마트 모듈러 건축 시장에도 진출한다.",
        	"positive_content":"북미 최대 공조 전시회에서 다양한 가정용, 상업용 공조 솔루션을 선보임",
        	"negative_content":"해당사항 없음"
        }
        
        ```
        
    - 결과
        - 이전에도 한번 나왔었던 Text Too Long 에러 발생했습니다.
        - 시스템 프롬프트 길이도 늘어나고, 기사 내용 길이도 가변적이기 때문에 HCX-003 모델이어도 Maximum Tokens 제한에 걸리는 것으로 판단되었습니다.
            - Maximum Tokens: 입출력 최대 합게 **8192** 토큰까지 가능, 입력은 최대 **7600** 토큰
            
              ![응답 예시 1개 추가시 text too long](https://github.com/user-attachments/assets/1db01ed7-06b3-4e2b-892a-a97976186bf3)

           

## 문제 해결 시도 3

- 요약 요청을 보내기 전에 토큰 개수를 먼저 계산해서, 만약 제한에 걸리는 양이라면 기사 내용을 하나씩 줄여가는 방식을 시도해 보았습니다.

### 토큰 개수 계산 요청

- 참고자료: [토큰 계산기(챗)](https://api.ncloud-docs.com/docs/clovastudio-tokenizerhcx)
- 예시 결과
    - 시스템 프롬프트 토큰 계산 결과
        
        ![토큰 갯수 계산 system](https://github.com/user-attachments/assets/fa0398d5-1e36-4fec-ac09-7309f614d6fd)
        
    - 유저 프롬프트 토큰 계산 결과
        
        ![토큰 갯수 계산 user 1차](https://github.com/user-attachments/assets/db122c37-e7a0-4127-9d9c-8eccb9fca2a5)
        
    - 입력 총합 **8142**(687 + 7455) 토큰으로 입력 제한(**7600**)을 넘는 현상이 발생하는 것을 확인할 수 있었습니다.

### 토큰 개수 계산 로직

```tsx
async calculateToken(stockNewsData: CrawlingDataDto) {
  try {
    const clovaTokenResponse = await axios.post(
      this.CLOVA_TOKEN_URL,
      {
        messages: [
          {
            role: 'system',
            content: this.getSystemPrompt(),
          },
          {
            role: 'user',
            content: JSON.stringify(stockNewsData),
          },
        ]
      },
      {
        headers: this.getHeaders(),
      },
    );

    const messages = clovaTokenResponse.data.result.messages;
    const totalToken = messages.reduce((acc: number, message: any) => {
      return acc + message.count;
    }, 0);

    this.logger.info(`token length: ${totalToken}`);

    return totalToken;
  } catch (error) {
    ...
  }
}
```

### 토큰 개수에 따라 뉴스 제거

```tsx
// 토큰 수 계산
let tokenLength = await this.newsSummaryService.calculateToken(stockNewsData);

while (tokenLength > 7600) {
  this.logger.warn('Token length is too long. Reducing news data');
  stockNewsData.news.pop();
  tokenLength = await this.newsSummaryService.calculateToken(stockNewsData);
}

this.logger.info(`final token length: ${tokenLength}`);
```

### 최종 결과

- 처음 5개의 종목은 요약이 가능했지만, 이후 5개는 실패했습니다.
    - 처음 5개 종목의 요약 응답은 프롬프트에 명시해주었던 출력 형식을 만족하는 형태로 왔습니다. (stock_id, stock_name, link, ...)
    - 이후 5개 종목의 경우 분당 요청 토큰 갯수(TPM, Tokens Per Minute)가 기준치를 초과해서 요약 실패하는 것으로 판단되었습니다.
        - TPM 제한은 30,000
        - 현재 요청량은 43,273
```
[2025-02-10 17:13:56.667][info]: token length: 8025
[2025-02-10 17:13:56.667][warn]: Token length is too long. Reducing news data
[2025-02-10 17:13:56.770][info]: token length: 7713
[2025-02-10 17:13:56.770][warn]: Token length is too long. Reducing news data
[2025-02-10 17:13:56.885][info]: token length: 6629
[2025-02-10 17:13:56.886][info]: final token length: 6629
[2025-02-10 17:14:16.496][info]: Summarized news: {"stock_id":"005930","stock_name":"삼성전자","link":"https://n.news.naver.com/mnews/article/015/0005092112?sid=105,https://n.news.naver.com/mnews/article/001/0015201924?sid=101,https://n.news.naver.com/mnews/article/003/0013056587?sid=100,https://n.news.naver.com/mnews/article/082/0001310979?sid=101,https://n.news.naver.com/mnews/article/057/0001870889?sid=100,https://n.news.naver.com/mnews/article/014/0005306121?sid=101,https://n.news.naver.com/mnews/article/241/0003412482?sid=105","title":"삼성전자, 북미 최대 공조 전시회에서 고효율 제품 선봬","summary":"삼성전자가 2월 10일부터 12일까지 미국 플로리다주 올랜도에서 열리는 북미 최대 공조 전시회 'AHR 엑스포'에 참가해 가정용·상업용 공조 솔루션을 다양하게 선보였다. 특히, 고효율 하이브리드 인버터 실외기 '하이렉스 R454B', 가정용 히트펌프 'EHS', 고효율 시스템에어컨 R32 'DVM' 라인업 등이 주목받았다. 또한, 북미 가정용 유니터리 시장을 공략하기 위해 실내기와 호환성이 뛰어나고 설치가 용이한 고효율 하이브리드 하이렉스 실외기를 전시해 차별화된 솔루션을 제시했다.","positive_content":"다양한 고효율 제품 라인업을 통해 북미 시장에서의 경쟁력 강화","negative_content":"해당사항 없음"}
[2025-02-10 17:14:16.997][info]: token length: 4724
[2025-02-10 17:14:16.999][info]: final token length: 4724
[2025-02-10 17:14:31.344][info]: Summarized news: {"stock_id":"000660","stock_name":"SK하이닉스","link":"https://n.news.naver.com/mnews/article/421/0008065469?sid=101,https://n.news.naver.com/mnews/article/015/0005091757?sid=101,https://n.news.naver.com/mnews/article/024/0000094841?sid=101,https://n.news.naver.com/mnews/article/277/0005543808?sid=101,https://n.news.naver.com/mnews/article/011/0004448453?sid=101,https://n.news.naver.com/mnews/article/018/0005939784?sid=101","title":"SK하이닉스, 반도체 업황 우려와 관세 리스크로 약세","summary":"SK하이닉스가 반도체 업황 우려와 미국의 관세 부과 리스크로 인해 약세를 보이고 있다. 1월 MCP 수출금액이 전달 대비 30% 가까이 급감했으며, HBM 시장이 계절적 수요 변동에 민감하게 반응하기 시작한 것으로 보인다. 또한, 트럼프 대통령이 쏘아올린 관세 공포에 반도체주가 동반 약세를 보이고 있으며, 상호 관세가 한국에도 미칠 것이란 전망이 나오고 있다.","positive_content":"반도체 수요 증가와 기술 발전으로 인한 성장성 기대","negative_content":"반도체 업황 둔화 우려, 미국의 관세 부과 리스크"}
[2025-02-10 17:14:31.779][info]: token length: 4575
[2025-02-10 17:14:31.780][info]: final token length: 4575
[2025-02-10 17:14:48.932][info]: Summarized news: {"stock_id":"373220","stock_name":"LG에너지솔루션","link":"https://n.news.naver.com/mnews/article/003/0013057235?sid=105,https://n.news.naver.com/mnews/article/001/0015202353?sid=105,https://n.news.naver.com/mnews/article/018/0005939696?sid=101,https://n.news.naver.com/mnews/article/469/0000848152?sid=101,https://n.news.naver.com/mnews/article/030/0003282554?sid=105,https://n.news.naver.com/mnews/article/243/00072456?sid=101,https://n.news.naver.com/mnews/article/008/0005150774?sid=101","title":"국내 최대 해상 풍력단지 운영 및 배터리 기술 개발","summary":"LG에너지솔루션이 국내 최대 규모 해상풍력단지인 제주 한림해상풍력단지의 재생에너지 입찰 서비스 운영사로 선정되었다. 또한, 이재헌 LG엔솔 상무가 전기차 배터리 수명과 성능을 향상 시키는 기술을 개발하여 대한민국 엔지니어상을 수상하였다. 이를 통해 LG에너지솔루션은 재생에너지 분야에서의 경쟁력을 강화하고, 전기차 배터리 기술 개발에 더욱 박차를 가할 것으로 기대된다.","positive_content":"국내 최대 해상 풍력단지 운영을 통한 재생에너지 분야 경쟁력 강화 및 수익 창출. 배터리 기술 개발을 통한 전기차 시장에서의 점유율 확대 기대","negative_content":"해당사항 없음"}
[2025-02-10 17:14:49.310][info]: token length: 4457
[2025-02-10 17:14:49.311][info]: final token length: 4457
[2025-02-10 17:15:06.865][info]: Summarized news: {"stock_id":"207940","stock_name":"삼성바이오로직스","link":"https://n.news.naver.com/mnews/article/293/00063534?sid=101,https://n.news.naver.com/mnews/article/015/0005091941?sid=101,https://n.news.naver.com/mnews/article/001/0015198561?sid=101,https://n.news.naver.com/mnews/article/011/0004447889?sid=101,https://n.news.naver.com/mnews/article/003/0013052655?sid=101,https://n.news.naver.com/mnews/article/081/0003516550?sid=101,https://n.news.naver.com/mnews/article/005/0001755993?sid=101","title":"삼성바이오로직스, 분식회계 의혹 무죄 판결 및 성장 기대감","summary":"삼성바이오로직스는 분식회계 의혹과 관련한 2심 재판에서 무죄 판결을 받았다. 검찰은 삼성바이오로직스가 2015년 회계처리를 변경해 기업가치를 부풀렸고, 이를 기반으로 삼성물산과 제일모직 간 합병을 정당화하려 했다고 주장했으나, 법원은 이를 인정하지 않았다. 한편, 삼성바이오로직스는 글로벌 위탁생산(CMO) 시장에서 압도적인 성장세를 보이며 기업가치가 지속적으로 높아지고 있다. 2023년과 2024년 연이은 실적 호조로 현재의 주가 상승이 단순한 기대감이 아니라 실제 매출과 영업이익 증가에 따른 기업가치 반영이라는 점이 주목된다.","positive_content":"분식회계 의혹 무죄 판결로 인한 법적 리스크 해소. 글로벌 CMO 시장에서의 높은 성장세와 실적 호조로 기업가치 상승","negative_content":"해당사항 없음"}
[2025-02-10 17:15:07.278][info]: token length: 4610
[2025-02-10 17:15:07.279][info]: final token length: 4610
[2025-02-10 17:15:23.233][info]: Summarized news: {"stock_id":"005380","stock_name":"현대차","link":"https://n.news.naver.com/mnews/article/003/0013056682?sid=101,https://n.news.naver.com/mnews/article/015/0005091972?sid=103,https://n.news.naver.com/mnews/article/001/0015201630?sid=101,https://n.news.naver.com/mnews/article/011/0004448628?sid=102,https://n.news.naver.com/mnews/article/003/0013052045?sid=101,https://n.news.naver.com/mnews/article/119/0002921484?sid=101,https://n.news.naver.com/mnews/article/022/0004009497?sid=101,https://n.news.naver.com/mnews/article/092/0002362452?sid=103,https://n.news.naver.com/mnews/article/448/00507418?sid=101","title":"현대차, 캐스퍼 일렉트릭 크로스 출시","summary":"현대자동차가 오는 11일 소형 전기 SUV 모델인 '캐스퍼 일렉트릭 크로스'를 출시한다. 이번 모델은 기존 캐스퍼 일렉트릭에 아웃도어 감성을 더한 디자인이 특징이며, 1회 충전 시 285km 주행이 가능하다. 판매 가격은 3,190만원이다.","positive_content":"아웃도어 감성을 더한 디자인으로 상품성 강화","negative_content":"해당사항 없음"}
[2025-02-10 17:15:23.649][info]: token length: 4904
[2025-02-10 17:15:23.649][info]: final token length: 4904
[2025-02-10 17:15:23.790][error]: Failed to summarize news: status=42901, data=Too many requests - rate exceeded
[2025-02-10 17:15:23.791][error]: Failed to summarize news
[2025-02-10 17:15:24.141][info]: token length: 3485
[2025-02-10 17:15:24.141][info]: final token length: 3485
[2025-02-10 17:15:24.227][error]: Failed to summarize news: status=42901, data=Too many requests - rate exceeded
[2025-02-10 17:15:24.227][error]: Failed to summarize news
[2025-02-10 17:15:24.437][info]: token length: 2380
[2025-02-10 17:15:24.438][info]: final token length: 2380
[2025-02-10 17:15:24.503][error]: Failed to summarize news: status=42901, data=Too many requests - rate exceeded
[2025-02-10 17:15:24.504][error]: Failed to summarize news
[2025-02-10 17:15:24.747][info]: token length: 2545
[2025-02-10 17:15:24.747][info]: final token length: 2545
[2025-02-10 17:15:24.820][error]: Failed to summarize news: status=42901, data=Too many requests - rate exceeded
[2025-02-10 17:15:24.820][error]: Failed to summarize news
[2025-02-10 17:15:25.111][info]: token length: 4964
[2025-02-10 17:15:25.112][info]: final token length: 4964
[2025-02-10 17:15:25.198][error]: Failed to summarize news: status=42901, data=Too many requests - rate exceeded
[2025-02-10 17:15:25.201][error]: Failed to summarize news

```


---

# 클로바 API 응답 형식 오류 해결 2일차

## 다시 발생한 에러

- 1일차에 응답 형식에 대한 문제는 어느 정도 해결이 된 것 같았으나, 2일차에 똑같은 프롬프트를 사용해도 응답 형식이 이상해지는 문제가 발생했습니다.

### 문제 상황1

- stockId, stockName 필드 key값에 대한 문제가 여전히 존재

  ![image](https://github.com/user-attachments/assets/1cfec030-5688-4617-8d79-8c8a5f66a8a3)


### 문제 상황2

- JSON 형태로 응답이 오지 않는 문제가 새롭게 발생
  
  ![image](https://github.com/user-attachments/assets/24113835-718d-4846-9094-3ac3dc55f718)


## 팀원분들과 함께한 응답 형식 문제 해결 과정

### 프롬프트 다시 갈아엎기

- 팀원분들의 도움과 함께 새롭게 시도해 보았습니다.
- 프롬프트에서 제약 사항에 형식에 대한 조건을 더 명확하고 자세하게 작성했습니다. (JSON 형태로 가져오는 것을 최우선으로 적용했습니다)
- 또한, 출력 예시의 경우 너무 긴 형태보다 간단하지만 형식은 확실하게 파악할 수 있는 형태로 변경했습니다.

#### 변경된 프롬프트의 핵심 내용

```
    [제약 사항]
    1. 모든 뉴스 기사의 내용을 종합적으로 고려하여 분석합니다.
    2. positive_content 와 negative_content 내용이 없는 경우 "해당사항 없음"으로 작성합니다.
    3. 요약과 분석은 객관적이고 사실에 기반하여 작성합니다.
    4. 특정 종목의 stock_id를 모르는 경우 빈 문자열("")을 반환합니다.
    5. 반드시 JSON 형식으로만 응답하며, 다른 어떤 텍스트도 포함하지 않습니다.
    6. JSON 응답 전후에 어떠한 설명이나 부가 텍스트를 추가하지 않습니다.
    7. JSON의 각 필드는 큰따옴표(")로 묶어야 합니다.
    8. 응답은 단일 JSON 객체여야 하며, 최상위 레벨에 다른 텍스트가 있으면 안 됩니다.
    
    [응답 예시]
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

### 기사 원문의 내용 줄이기

- 각 종목당 10개 기사를 요약하는 것이 기존 목표였지만, 이 경우 토큰 사용량이 크고 부정확한 응답 형식을 사용할 가능성이 높아 보여서 기사 개수를 종목당 5개로 줄였습니다.

  - display=10 -> display=5

```ts
// naver news API 이용해 뉴스 정보 얻어오기
  async getNewsLinks(stockName: string) {
    const encodedStockName = encodeURI(stockName);
    const newsUrl = `${process.env.NAVER_NEWS_URL}?query=${encodedStockName}&display=5&sort=sim`;
    ...
  }
```

### 최종 결과

- 최종적으로 총 10개의 종목에 대하여 각 종목당 5개의 기사 내용을 바탕으로 뉴스 요약 데이터를 생성하고 저장하는 데 성공할 수 있었습니다.

  ![image](https://github.com/user-attachments/assets/1e7dc012-0261-4601-b170-e2b00ae1261c)

---


