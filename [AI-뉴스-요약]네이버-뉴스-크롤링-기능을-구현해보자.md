# 🤔뉴스 요약 AI에 크롤링이 왜 필요해?

- 우리 팀의 AI 리팩토링 주제는 뉴스 요약 AI로 정해졌다. 뉴스 요약 AI는 코스피 시가 총액 상위 10개 기업의 최근 뉴스를 요약해서 긍정적/부정적 내용을 요약해주는 서비스이다. 자세한 내용은 [뉴스 요약 AI 서비스 기획안](https://github.com/boostcampwm-2024/refactor-web40-juchumjuchum/wiki/%EB%89%B4%EC%8A%A4-%EC%9A%94%EC%95%BD-AI-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B8%B0%ED%9A%8D%EC%95%88)에서 확인할 수 있다.
- 처음에는 호기롭게 뉴스내용을 요약해주는 API가 있을거라 생각했다. 찾아봤지만, 도저히 찾을 수 없었다... 
- 뉴스 내용을 요약해주는 API는 없었지만, 검색어에 대한 뉴스들을 보내주는 API는 존재해서 해당 API들을 비교해서 어떤 API가 우리 프로젝트에 가장 적합한지 찾아보았다.
#### API 비교
|API|장점|단점|
|:-:|:-:|:-:|
|뉴스토어 API | 무료 API <br>  API 보낼떄 옵션값이 다양해 원하는 조건에 맞게 뉴스기사를 검색할 수 있음| - 옵션이 너무 많다보니 우리 프로젝트에 적합한 옵션을 찾는 과정이 복잡할것을 예상됨<br> - 기사의 모든 내용을 다보내주지 않다보니 자세한 기사 내용을 파악하기 위해서는 크롤링 과정이 필요|
|딥서치 뉴스 API| 한달 300건까지 무료 <br> 키워드에 대해서 가장 자세하게 뉴스 정보르루 반환해주기 떄문에 따로 부가적인 과정없이 바로 AI가 뉴스 내용을 요약하는데 사용할 수 있음| - 비싼 비용|
|네이버 뉴스 API|무료API(하루 호출 한도 25,000회) <br> 간단하게 검색어만으로도 네이버 뉴스 페이지에 있는 뉴스들을 반환받을 수 있음|내용이 요약되서 오다보니, 자세한 기사내용을 파악하기위해서는 크롤링 과정이 필요|

## 우리 서비스에 적합한 API는?
- 가장 적합한 서비스는 딥서치 뉴스 API라고 판단되지만, 비용문제가 너무 큰이유로 딥서치 뉴스 API는 제외했다.
- 딥서치 뉴스 API를 제외하고 두 API는 모두 기사 내용 전체를 제공해주기보다는 부분적으로 제공해주기 떄문에, AI를 이용해 내용을 요약하기 위해서는 실제 기사 사이트에 들어가 기사 내용을 크롤링 하는 과정이 필요했다. 
- 기사 사이트마다 상이한 HTML 구조를 갖기 때문에 모든 사이트를 크롤링하는 것은 현실적으로 한계가 있다고 판단했고 따라서 뉴스토 API도 적합하지 않다고 판단했다.

```json
{
    "lastBuildDate": "Tue, 04 Feb 2025 14:13:21 +0900",
    "total": 13018174,
    "start": 1,
    "display": 10,
    "items": [
        {
            "title": "&lt;2025 해양수산 전망대회 : 해운·물류·항만 세션&gt; 전자상거래의 급성장...",
            "originallink": "https://www.hdhy.co.kr/news/articleView.html?idxno=31253",
            "link": "https://www.hdhy.co.kr/news/articleView.html?idxno=31253",
            "description": "최석우 KMI 항만수요분석연구실장의 '항만물동량 전망과 과제' 발표에서 국내 항만 물동량이 완만한 회복세를 보이며, 2025년에는 <b>코로나</b>19 이전 수준을 회복할 것으로 내다봤다. ▶ 부산항, 국내 1위 항만 유지… 중소... ",
            "pubDate": "Tue, 04 Feb 2025 14:12:00 +0900"
        },
        {
            "title": "인천시, 여권민원 시니어 도우미 사업 시행…올해 여권발급건수 30만 전...",
            "originallink": "http://www.kihoilbo.co.kr/news/articleView.html?idxno=1130505",
            "link": "http://www.kihoilbo.co.kr/news/articleView.html?idxno=1130505",
            "description": "시의 여권 발급량은 2023년 34만479건으로 <b>코로나</b> 앤데믹 이후 최다 발급 건수를 기록한 이후 지난해에도 31만9천812건으로 2년 연속 30만 건을 넘었다. 올해도 공휴일이 119일로 주말을 포함한 3일 이상 연휴가 여섯 차례에... ",
            "pubDate": "Tue, 04 Feb 2025 14:10:00 +0900"
        },
        {
            "title": "로슈, 2024년 매출 663.34억弗 전년比 7% ↑",
            "originallink": "https://www.yakup.com/news/index.html?mode=view&cat=16&nid=305713",
            "link": "https://www.yakup.com/news/index.html?mode=view&cat=16&nid=305713",
            "description": "또한 로슈는 ‘<b>코로나</b>19’ 관련제품들을 제외하면 그룹 전체적으로 볼 때 2024 회계연도에 9% 매출성장율을 기록한 것으로 분석됐다.토마스 쉬네커 회장은 “2024년이 로슈에 강력한 한해였다(a strong year)”면서 “4... ",
            "pubDate": "Tue, 04 Feb 2025 14:08:00 +0900"
        },
        {
            "title": "&quot;교도소 수용실 너무 좁아 인권침해&quot; 손해배상 소송… 1심은 40만 원 배...",
            "originallink": "https://www.busan.com/view/busan/view.php?code=2025020413550785893",
            "link": "https://n.news.naver.com/mnews/article/082/0001310169?sid=102",
            "description": "당시에는 <b>코로나</b>19 확산으로 재소자를 감염증으로부터 보호하기 위해 확진자와 밀접 접촉자 등을 분리 격리를 할 수 없었는데, 광주교도소 수용률이 120% 이상으로 포화상태인 점 등 특별한 사정이 있었다고 봤다. A... ",
            "pubDate": "Tue, 04 Feb 2025 14:08:00 +0900"
        },
        {
            "title": "지난해 한국 들어온 북한이탈주민 236명",
            "originallink": "https://www.sedaily.com/NewsView/2GOU8876VP",
            "link": "https://n.news.naver.com/mnews/article/011/0004446477?sid=100",
            "description": "다만 <b>코로나</b>19 이후로 북중 국경 통제가 삼엄해지면서 탈북 자체가 어려운 상황이다. 통일부 관계자는 “북한이탈주민들이 경유한 국가들은 비공개를 조건으로 한국에 협조하고 있기 때문에, 구체적인 탈북 경로는... ",
            "pubDate": "Tue, 04 Feb 2025 14:07:00 +0900"
        },
         
    ]
}
```
- 네이버 뉴스 API를 사용할 경우 위 와 같은 응답이 오는데 이 때 link가 `n.news.naver.com`인 경우가 있는것을 파악했고, 이를 이용하기로 결정했다.
- 네이버 뉴스 API롤 사용해서 얻은 응답 중 link가 `n.news.naver.com`인 경우만을 필터링 하여 크롤링에 사용하는 방식을 사용하기로했다.

# 📤 크롤링을 해보자

## 크롤링 로직 

![image](https://github.com/user-attachments/assets/32dd60cb-1d80-4ee9-ae97-639607ecab52)

- 뉴스 요약 서비스는 간단하게 표현하면 위와같은 로직을 가진다.
- 저 전체 로직 중 뉴스 API로 정보 얻어오기, 뉴스 필터링하기, 크롤랑하기 3과정을 다뤄볼 예정이다. 

##  네이버 뉴스 API로 정보 얻어오기

- API를 사용하는 자세한 방법은 [네이버 뉴스 API](https://developers.naver.com/docs/serviceapi/search/news/news.md)에서 알 수 있다.

```typescript
  async getNewsLinks(stockName: string) {
    const encodedStockName = encodeURI(stockName);
    const newsUrl = `${process.env.NAVER_NEWS_URL}?query=${encodedStockName}&display=25&sort=sim`;
    try {
      const res: NewsInfoDto = await axios(newsUrl, {
        method: 'GET',
        headers: {
          'X-Naver-Client-Id': process.env.NAVER_CLIENT_ID,
          'X-Naver-Client-Secret': process.env.NAVER_CLIENT_SECRET,
        },
      }).then((r) => r.data);
      return {
        stock: stockName,
        response: await this.extractNaverNews(res),
      };
    } catch (err) {
      this.logger.error(err);
    }
  }

  async extractNaverNews(newsData: NewsInfoDto) {
    return newsData.items.filter((e) => e.link.includes('n.news.naver.com'));
  }
```

- NewsCrawlingService에서 네이버 뉴스 API를 이용해서 뉴스 정보를 얻어오고, link가 `n.news.naver.com`인 기사들만 필터링하는 과정을 담은 함수이다.

#### getNewsLinks 함수

- 네이버 뉴스 API로 요청을 보내 응답을 받아오는 함수로, 받아온 응답중 link가 네이버 뉴스 기사들만 필터링 해주는 함수 extractNaverNews를 이용해서 { stcok : "종목 이름", response :   [{뉴스 기사1 객체}, {뉴스 기사2 객체}..]}형식으로 반환해준다.

```JSON
{
   "stock_name": "삼성전자",
    "news" : [	
               {
		  "date": "2025-02-05 16:55:10",
                  "title": "sth",
                  "content": "sthsth",
                  "url": "https://asdfsdf.com",
		},
		{
		  "date": "2025-02-05 16:55:10",
                  "title": "sth",
                  "content": "sthsth",
                  "url": "https://asdfsdf.com",
		}
]
}
```

- 위와 같은 형식으로 반환한다.

## 네이버 뉴스에서 원하는 정보 크롤링하기

- 네이버 뉴스에서 원하는 정보를 얻기위해서는 뉴스 요약 서비스에 필요한 정보와 네이버뉴스의 HTML 구조를 살펴보자.

### 크롤링에 필요한정보

- 크롤링에 필요한 정보로는 기사의 제목, 기사의 등록 일시, 기사의 내용, 기사 URL 총 4가지였다. 
```JSON
{
    "date": "2025-02-05 16:55:10",
    "title": "sth",
    "content": "sthsth",
    "url": "https://asdfsdf.com",
}		
```

### 네이버 뉴스 HTML 분석하기

![image](https://github.com/user-attachments/assets/6093df3c-a869-4155-996a-d1f3c9410d2c)


- 네이버 뉴스 HTML에서 우리에게 필요한 정보를 추출하기위해서 구조를 분석해보자

#### date
- 
![image](https://github.com/user-attachments/assets/dcadff1b-5bf1-4301-9dc6-5aae697d4649)

```HTML
<span class="media_end_head_info_datestamp_time _ARTICLE_DATE_TIME" data-date-time="2025-02-04 14:08:18" data-date-time-age-in-minutes="3289">2025.02.04. 오후 2:08</span>
```

- 위처럼 `media_end_head_info_datestamp_time _ARTICLE_DATE_TIME`클래스에서 `data-date-time="2025-02-04 14:08:18"` 값을 가지는 것을 알 수 있었고 date값에는 이를 추출하면 될것 같다.

#### title
![image](https://github.com/user-attachments/assets/a4e4446c-9121-4add-b07e-61bc7440ab95)

```HTML
<h2 id="title_area" class="media_end_head_headline"><span>"교도소 수용실 너무 좁아 인권침해" 손해배상 소송… 1심은 40만 원 배상 판결, 항소심은</span></h2>
```
- title은 `title_area`라는 id를 가진 요소에서 text값을 추출하면 될것 같다.

#### content

![image](https://github.com/user-attachments/assets/baf9662b-63a2-40f8-a4a6-5b4838a8ccff)

```HTML
<article id="dic_area" class="go_trans _article_content" style="-webkit-tap-highlight-color: rgba(0,0,0,0)">
			<span class="end_photo_org"><div class="nbd_im_w _LAZY_LOADING_WRAP ">
	<div class="nbd_a _LAZY_LOADING_ERROR_HIDE" id="img_a1">
		<img id="img1" class="_LAZY_LOADING _LAZY_LOADING_INIT_HIDE" alt="위 사진은 기사와 직접적인 연관 없음. 이미지투데이 제공" style="" src="https://imgnews.pstatic.net/image/082/2025/02/04/0001310169_001_20250204140818841.jpg?type=w860">
	</div>
</div><em class="img_desc">위 사진은 기사와 직접적인 연관 없음. 이미지투데이 제공</em></span><br><br>교도소 재소자가 "협소한 공간에 수용돼 인권을 침해받았다"고 국가를 상대로 손해배상 소송을 제기했으나, 1·2심 판단이 엇갈렸다.<br><br>4일 광주지법 민사2부는 A 씨가 국가를 상대로 제기한 손해배상 소송 항소심에서 원고 일부 승소 판결한 1심을 취소하고, 원고 패소 판결했다고 밝혔다.<br><br>A 씨는 "2021년 교도소 수감 시절 여러 사람이 섞여 비좁은 혼거 수용실에 장기간 수용돼 인간으로서 존엄과 가치를 침해받았다"며 정신적 손해배상을 청구했다.<br><br>1심은 A 씨가 1인당 2㎡ 이하 혼거 수용실에 40일 동안 수용된 사실을 인정해 40만 원을 배상하라고 판결했다.<br><br>하지만 항소심 재판부는 A 씨가 1인당 2㎡ 이하 혼거 수용실 수용된 사실은 인정했으나 당시 특수성을 고려했다.<br><br>당시에는 코로나19 확산으로 재소자를 감염증으로부터 보호하기 위해 확진자와 밀접 접촉자 등을 분리 격리를 할 수 없었는데, 광주교도소 수용률이 120% 이상으로 포화상태인 점 등 특별한 사정이 있었다고 봤다.<br><br>A 씨는 이 판결을 받아들이지 않고 대법원에 상소했다.<br><br>
		</article>
```
 - content는 dic_area라는 id를 가진 요소에서 text값을 추출하면 될것 같다.

#### url
- url은 이미 매개변수로 주어진 값이기 때문에 따로 크롤링 할필요없이 사용할 수 있다.

### 크롤링 함수

```typescript
  // 얻어온 뉴스 정보들 중 naver news에 기사가 있는 사이트에서 제목, 본문, 생성 날짜등을 크롤링해오기
  async crawling(stock: string, news: NewsItemDto[]) {
    return {
      stockName: stock,
      news: await Promise.all(
        news.map(async (n) => {
          const url = decodeURI(n.link);
          return await axios(url, {
            method: 'GET',
            headers: {
              'User-Agent':
                'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3',
              'Accept-Language': 'ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7',
            },
          }).then(async (r) => {
            const htmlString = await r.data;
            const $ = cheerio.load(htmlString);

            const date = $('span._ARTICLE_DATE_TIME').attr('data-date-time');
            const title = $('#title_area').text();
            const content = $('#dic_area').text();
            return {
              date: date,
              title: title,
              content: content,
              url: url,
            };
          });
        }),
      ),
    };
  }
```

- 필터링한 기사들을 크롤링하는 함수이다.
- node.js에서 크롤링 시 DOM 조작을 위해서는 DOMParser를 사용하지 못한다고 한다. 따라서 cheerio라는 라이브러리를 사용해서 크롤링을 진행했다. 
- date는 위에서 서술한 것처럼 `$('span._ARTICLE_DATE_TIME').attr('data-date-time')`를 이용해서 값을 가져왔다.
- title는 위에서 서술한 것처럼 `$('#title_area').text();`를 통해서 값을 가져왔다.
- content는 위에서 서술한 것처럼 `$('#dic_area').text();`를 통해서 값을 가져왔다. 

#### 크롤링 이후인 AI요약과 DB 저장은 다른 개발일지를 통해서 서술할 예정이다.