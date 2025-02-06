## 개요

- 뉴스 크롤링 기능, 뉴스 요약 기능, db 저장 기능을 병합하면서 하나의 완성된 뉴스 요약 AI 서비스를 도입하려고 시도했습니다.
- 코드를 병합하여 테스트하는 과정에서 다음과 같은 문제들을 겪었습니다.


## 겪었던 문제

### 문제 1. clova가 응답시 field 명을 맘대로 바꾸는 문제

- 프롬프트에서 “stock_id”, “stock_name” 로 필드명을 지정해 주었는데, 마음대로 “stockId”, “stockName”으로 바꿔서 응답
    - 응답 결과 일부
        
        ```text
        Summarized news: {"stockId":"005930","stockName":"삼성전자" ...
        ```
        
    - dto 변환 시 undefined
        
        ```tsx
        CreateStockNewsDto {
          stock_id: undefined,
          stock_name: undefined,
          link: 'https://n.news.naver.com/mnews/article/243/0000072302?sid=101,https://n.news.naver.com/mnews/article/001/0015194549?sid=105,https://n.news.naver.com/mnews/article/421/0008057997?sid=101,https://n.news.naver.com/mnews/article/030/0003281661?sid=105,https://n.news.naver.com/mnews/article/366/0001051608?sid=105,https://n.news.naver.com/mnews/article/421/0008057997?sid=101,https://n.news.naver.com/mnews/article/009/0005439414?sid=101,https://n.news.
                                                                                                                                                                                                                                            .naver.com/mnews/article/366/0001051608?sid=105,https://n.news.naver.com/mnews/article/629/0000362219?sid=101,https://n.news.naver.com/mnews/article/018/0005937398?sid=101',
          title: 'SK하이닉스, 메모리 업계 최초 글로벌 자동차산업 정보 보안 인증 TISAX 획득',
          summary: 'SK하이닉스가 메모리 업계 최초로 글로벌 자동차산업 정보 보안 인증인 TISAX를 획득하였다. TISAX는 독일 자동차산업협회(VDA)가 만든 평가 기준을 기반으로 유럽자동차제조·공급협회(ENX)가 운영하는 글로벌 정보 보안 인증 체계로, 자동차산업 공급망 내 기업 간 정보 보안 표준화를 목표로 한다.',
          positive_content: '미래 자동차 기술 구현에 필수적인 고성능 메모리 설루션 개발을 가속화함으로써 자동차용 반도체 시장을 선도할 수 있으며, 협력사들과 보안 인증 결과를 공유하여 중복 비용을 최소화하고 장기적인 비즈니스 추진이 가능하.',
          negative_content: '해당사항 없음'
        }
        CreateStockNewsDto {
          stock_id: undefined,
          stock_name: undefined,
          link: 'https://n.news.naver.com/mnews/article/243/0000072302?sid=101,https://n.news.naver.com/mnews/article/001/0015194549?sid=105,https://n.news.naver.com/mnews/article/421/0008057997?sid=101,https://n.news.naver.com/mnews/art
        icle/030/0003281661?sid=105,https://n.news.naver.com/mnews/article/366/0001051608?sid=105,https://n.news.naver.com/mnews/article/421/0008057997?sid=101,https://n.news.naver.com/mnews/article/009/0005439414?sid=101,https://n.news.naver.com/mnews/article/366/0001051608?sid=105,https://n.news.naver.com/mnews/article/629/0000362219?sid=101,https://n.news.naver.com/mnews/article/018/0005937398?sid=101',
          title: 'SK하이닉스, 메모리 업계 최초 글로벌 자동차산업 정보 보안 인증 TISAX 획득',
          summary: 'SK하이닉스가 메모리 업계 최초로 글로벌 자동차산업 정보 보안 인증인 TISAX를 획득하였다. TISAX는 독일 자동차산업협회(VDA)가 만든 평가 기준을 기반으로 유럽자동차제조·공급협회(ENX)가 운영하는 글로벌 정보 보안 인증 체계로, 자동차산업 공급망 내 기업 간 정보 보안 표준화를 목표로 한다.',
          positive_content: '미래 자동차 기술 구현에 필수적인 고성능 메모리 설루션 개발을 가속화함으로써 자동차용 반도체 시장을 선도할 수 있으며, 협력사들과 보안 인증 결과를 공유하여 중복 비용을 최소화하고 장기적인 비즈니스 추진이 가능하.',
          negative_content: '해당사항 없음'
        }
        ```
        

---

### 문제 2. clova가 응답시 field 값의 타입을 마음대로 바꾸는 문제

- “link” 필드를 string 형태로 지정해줬는데, clova가 임의로 배열형태 또는 string형태로 응답
    - 응답 결과
        
        ```tsx
        {
         "stockId": "005930",
         "stockName": "삼성전자",
         "link": [
           "https://n.news.naver.com/mnews/article/001/0015192143?sid=102",
           "https://n.news.naver.com/mnews/article/003/0013047207?sid=101", 
           "https://n.news.naver.com/mnews/article/018/0005936705?sid=101",
           "https://n.news.naver.com/mnews/article/031/0000906021?sid=105",
           "https://n.news.naver.com/mnews/article/277/0005542332?sid=105",
           "https://n.news.naver.com/mnews/article/032/0003349342?sid=101",
           "https://n.news.naver.com/mnews/article/003/0013049731?sid=101",
           "https://n.news.naver.com/mnews/article/003/0013046414?sid=101"
         ],
         "title": "삼성전자, 반도체 위기에도 고용 창출 및 글로벌 반도체 1위 탈환",
         "summary": "삼성전자가 반도체 부문의 위기 속에서도 신규 고용을 확대하며 국내 고용 1위 자리를 유지하였으며, 글로벌 시장조사업체 가트너의 발표에 따르면 삼성전자는 지난해 인텔을 제치고 글로벌 반도체 시장 1위를 탈환하였다. 메모리 반도체 가격 강세와 고부가가치 제품인 HBM의 수익성 향상이 그 요인으로 꼽힌다.",
         "positive_content": "글로벌 반도체 시장 1위 탈환으로 인한 기업 가치 상승과 고부가가치 제품인 HBM의 수익성 향상",
         "negative_content": "반도체 부문의 위기로 인한 불확실성 존재"
        }
        ```
        

### 해결 방안 (예정)

- 방안1 : stockId, sotckName은 클로바에서 받아오는게 아니라 db 에서 조회해 오는것으로 변경
- 방안2: 프롬프트 엔지니어링을 통해 출력 예시를 추가