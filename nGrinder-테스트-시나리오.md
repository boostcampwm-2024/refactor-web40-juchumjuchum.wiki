

# 요청을 보내도 부하테스트가 되지 않는 문제 발생

![Pasted image 20250114160553](https://github.com/user-attachments/assets/4cba5b15-21cf-41cc-ae94-8755cdf2ff2e)

- 위 아키텍처 설계도 처럼 `주춤주춤`은 public subnet에 `Nginx` , `Backend Server(NestJS)`, `Frontend Server(React)`로 구성되어 있음
- `http://juchumjuchum.site/`로 요청을 보냈을때 `Nginx` -> `Frontend Server` -> `Backend Server`로 요청이 전달됨 (`Nginx`는 리버스 프록시역할)
- 이를 보고 그냥 `http://juchumjuchum.site/`로 요청을 보내면 부하테스트가 정상적으로 작동될거라고 예상했지만 예상과는 다르게 문제가 발생
	- `http://juchumjuchum.site/`로 요청을 보냈을때 백엔드까지 요청이 오지 않는 문제가 발생

```groovy
/*
....
*/
	@Test
	public void test() {
		HTTPResponse response = request.GET("http://juchumjuchum.site/", params)

		if (response.statusCode == 301 || response.statusCode == 302) {
			grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)
		} else {
			assertThat(response.statusCode, is(200))
		}
	}
}

```

- Groovy 스크립트에서 `@Test`어노테이션의 `test`메소드에서 요청을 `http://juchumjuchum.site/`보내도록 해서 테스트 코드를 작성 후 아 테스트를 진행해봄

![Pasted image 20250114161023](https://github.com/user-attachments/assets/b23fc635-ac24-44f5-8e56-80b33cc703da)
-   위처럼 테스트 환경을 구성해서 테스트를 진행해 보았음

Nginx로그
![Pasted image 20250114161309](https://github.com/user-attachments/assets/ccfbb304-bbc4-4e43-b793-870ed19bb281)
Frontend Server 로그
![Pasted image 20250114161606](https://github.com/user-attachments/assets/b9b1da2a-5255-42a8-bfb9-78d0a36970f8)
- Nginx 로그를 확인해보면 Nginx에는 정상적으로 요청이 오는것을 확인할 수 있음
- Frontend Server 로그를 확인해보면 Nginx와 동일하게 정상적으로 요청 오는것을 확인할 수 있음음

Backend Server 로그
![Pasted image 20250114161537](https://github.com/user-attachments/assets/a885fef5-6f67-40a7-abc4-2c5f4fcb2c24)

- Backend Server 로그를 확인해보면 테스트 이전에 들어왔던 요청만 로그가 기록되어 있을뿐 테스트로 보낸 요청에대한 로그는 출력되지 않음
- 즉,Backend Server로 요청이 오지 않는다는 사실을 확인할 수 있음

## Backend Server API로 요청을 보내는 방식으로 변경

- 위 문제를 해결하기위해서 생각해낸 방법이 Backend Server에서 사용하는 API로 요청을 보내는 방식을 사용하기로 했음
![Pasted image 20250114163103](https://github.com/user-attachments/assets/0eeb7010-4d69-44f1-8ffd-80bda002b773)
-  브라우저에서 `http://juchumjuchum.site/`로 입장하면 위 네트워크 탭처럼 다양한 요청들을 보내는 것을 알 수 있는데 이때 정적인 요청은 제외하고, Backend Server의 API를 사용하는 것들만 요청을 보내면 Backend Server 부하테스트가 가능할것이라고 판단했음

-----------

# 테스트 시나리오를 작성해보자

- 테스트 시나리오 작성전 각 화면에서 사용되는 API들을 알아보자
### 화면별 사용되는 API

#### 메인 페이지
![Pasted image 20250114164028](https://github.com/user-attachments/assets/10763627-f4d1-4440-b6e1-72ff88de9e73)
- 메인페이지에는 위처럼 주식 정보, 주가 정보등이 노출된다.
- 아래 표에서 어떤 API 들이 사용되는지 확인해보자

| 메소드 | URL                                                                   | 설명                                    |
| :-: | :-------------------------------------------------------------------- | ------------------------------------- |
| GET | http://juchumjuchum.site/api/user/theme                               | 유저 테마 변경 API                          |
| GET | http://juchumjuchum.site/api/stock/fluctuation?limit=10&type=increase | 등가, 등락률 기반 주식 리스트를 조회합니다              |
| GET | http://juchumjuchum.site/api/stock/topViews?limit=5                   | 조회수 기반 주식 리스트 조회                      |
| GET | http://juchumjuchum.site/api/stock/index                              | 지표(코스피, 코스닥, 환율)의 최고, 최저, 현재, 변동률을 조회 |
| GET | http://juchumjuchum.site/api/auth/status                              | 로그인 상태를 확인                            |

#### 마이 페이지
![Pasted image 20250114164717](https://github.com/user-attachments/assets/cb66b352-b5f3-4303-92ec-7bb7da4fa4d1)

- 마이 페이지에서는 로그인 여부만 확인한다.
- 아래 표를 통해서 어떤 API를 사용하는지 알아보자

| 메소드 |                   URL                    | 설명           |
| :-: | :--------------------------------------: | ------------ |
| GET | http://juchumjuchum.site/api/user/theme  | 유저 테마 변경 API |
| GET | http://juchumjuchum.site/api/stock/user  | 유저 주식을 조회    |
| GET | http://juchumjuchum.site/api/auth/status | 로그인 상태를 확인   |
#### 로그인 페이지

![Pasted image 20250114165028](https://github.com/user-attachments/assets/c1a3f30c-030a-467b-ac87-851fc64739ad)

- 로그인 페이지에서는 구글 로그인/게스트 로그인 두가지 방법이 있지만, 테스트에서는 게스트 로그인을 사용해볼 예정이다.

| 메소드 |                      URL                       | 설명           |
| :-: | :--------------------------------------------: | ------------ |
| GET |    http://juchumjuchum.site/api/user/theme     | 유저 테마 변경 API |
| GET |    http://juchumjuchum.site/api/auth/status    | 로그인 상태를 확인   |
| GET | http://juchumjuchum.site/api/auth/tester/login | 게스트 로그인 요청   |

#### 주식 정보 조회
![Pasted image 20250114165613](https://github.com/user-attachments/assets/c8ef7152-48ef-4cd0-85ab-1b556a3c3697)

- 주식 상세정보 조회 페이지로 이 페이지에서 사용하는 API가 많아이는데 어떤 API를 사용하는지 아래 표에서 확인해보자

|  메소드   |                               URL                                | 설명                                    |
| :----: | :--------------------------------------------------------------: | ------------------------------------- |
|  GET   |         http://juchumjuchum.site/api/alarm/stock/070300          | 등록된 알림을 알림 아이디를 기준으로 찾을 수 있다          |
|  GET   |  http://juchumjuchum.site/api/chat?stockId=000020&order=latest   | 채팅을 스크롤하여 조회                          |
|  GET   |      http://juchumjuchum.site/api/stock/000020?timeunit=day      | 주식 정보 일단위 조회                          |
|  GET   |             http://juchumjuchum.site/api/user/theme              | 유저 테마 변경 API                          |
|  GET   | http://juchumjuchum.site/api/stock/user/ownership?stockId=000020 | 유저가 소유 주식을 확인                         |
|  GET   |         http://juchumjuchum.site/api/stock/000020/detail         | 시가 총액, EPS, PER, 52주 최고가, 52주 최저가를 조회 |
|  GET   |     http://juchumjuchum.site/api/stock/000020?timeunit=week      | 주식 정보 주 단위 조회                         |
|  GET   |     http://juchumjuchum.site/api/stock/000020?timeunit=month     | 주식 정보 월 단위 조회                         |
|  GET   |     http://juchumjuchum.site/api/stock/000020?timeunit=year      | 주식 정보 년 단위 조회                         |
|  GET   |             http://juchumjuchum.site/api/auth/status             | 로그인 상태를 확인                            |
|  POST  |             http://juchumjuchum.site/api/stock/user              | 유저가 소유 주식을 추가                         |
| DELETE |              http://juchumjuchum.site/api/stock/use              | 유저가 소유 주식을 삭제                         |
|  POST  |                http://juchumjuchum.site/api/alarm                | 알림 생성                                 |


## 테스트 시나리오

```
1. 메인 페이지 입장
2. 마이 페이지 입장
3. 게스트 로그인
4. 메인 페이지 입장
5. 주식 상세 정보확인
6. 관심 주식 추가
7. 관식 주식 삭제
8. 로그아웃 요청
```

- 지금 사용할 수 있는 기능들로만 테스트 시나리오를 간략하게 작성해보았다. 각 페이지펼 사용되는 API를 사용해서 테스트를 진행해볼 예정
- 테스트 시나리오로 테스트를 진행하기전에 Backend Server 부하테스트가 정상적으로 실행되는지 확인하기위해서 메인페이지 입장에 대해서만 부하테스트를 진행해보자

## 메인테스트 입장 부하테스트

```groovy
import static net.grinder.script.Grinder.grinder  
import static org.junit.Assert.*  
import static org.hamcrest.Matchers.*  
import net.grinder.script.GTest  
import net.grinder.script.Grinder  
import net.grinder.scriptengine.groovy.junit.GrinderRunner  
import net.grinder.scriptengine.groovy.junit.annotation.BeforeProcess  
import net.grinder.scriptengine.groovy.junit.annotation.BeforeThread  
import org.junit.Before  
import org.junit.Test  
import org.junit.runner.RunWith  
import org.ngrinder.http.HTTPRequest  
import org.ngrinder.http.HTTPRequestControl  
import org.ngrinder.http.HTTPResponse  
import org.ngrinder.http.cookie.Cookie  
import org.ngrinder.http.cookie.CookieManager  
  
@RunWith(GrinderRunner)  
class TestRunner {  
  
    public static GTest test  
    public static HTTPRequest request  
    public static Map<String, String> headers = [:]  
    public static Map<String, Object> params = [:]  
    public static List<Cookie> cookies = []  
  
    @BeforeProcess  
    public static void beforeProcess() {  
        HTTPRequestControl.setConnectionTimeout(300000)  
        test = new GTest(1, "juchumjuchum.site")  
        request = new HTTPRequest()  
        grinder.logger.info("before process.")  
    }  
  
    @BeforeThread  
    public void beforeThread() {  
        test.record(this, "testThemeChange")  
        test.record(this, "testStockFluctuation")  
        test.record(this, "testTopViews")  
        test.record(this, "testIndex")  
        test.record(this, "testStatus")  
        grinder.statistics.delayReports = true  
        grinder.logger.info("before thread.")  
    }  
  
    @Before  
    public void before() {  
        request.setHeaders(headers)  
        CookieManager.addCookies(cookies)  
        grinder.logger.info("before. init headers and cookies")  
    }  
  
    @Test  
    public void testThemeChange() {  
        HTTPResponse response = request.GET("http://juchumjuchum.site/api/user/theme")  
        if (response.statusCode == 301 || response.statusCode == 302) {  
            grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)  
        } else {  
            assertThat(response.statusCode, is(200))  
            if (response.statusCode != 200) {  
                grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)  
            }  
        }  
    }  
  
  
    @Test  
    public void testStockFluctuation() {  
        Map<String, Object> params = ["limit": "10", "type": "increase"]  
        HTTPResponse response = request.GET("http://juchumjuchum.site/api/stock/fluctuation", params)  
        if (response.statusCode == 301 || response.statusCode == 302) {  
            grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)  
        } else {  
            grinder.logger.info("Response Status Code: ${response.statusCode}")  
            assertThat(response.statusCode, is(200))  
        }  
    }  
  
    @Test  
    public void testTopViews() {  
        Map<String, Object> params = ["limit": "5"]  
        HTTPResponse response = request.GET("http://juchumjuchum.site/api/stock/topViews", params)  
        if (response.statusCode == 301 || response.statusCode == 302) {  
            grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)  
        } else {  
            grinder.logger.info("Response Status Code: ${response.statusCode}")  
            assertThat(response.statusCode, is(200))  
        }  
    }  
  
    @Test  
    public void testIndex() {  
        HTTPResponse response = request.GET("http://juchumjuchum.site/api/stock/index")  
        if (response.statusCode == 301 || response.statusCode == 302) {  
            grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)  
        } else {  
            grinder.logger.info("Response Status Code: ${response.statusCode}")  
            assertThat(response.statusCode, is(200))  
        }  
    }  
  
    @Test  
    public void testStatus() {  
        HTTPResponse response = request.GET("http://juchumjuchum.site/api/auth/status")  
        if (response.statusCode == 301 || response.statusCode == 302) {  
            grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)  
        } else {  
            grinder.logger.info("Response Status Code: ${response.statusCode}")  
            assertThat(response.statusCode, is(200))  
        }  
    }  
}
```

![Pasted image 20250115160713](https://github.com/user-attachments/assets/90991b25-68bb-4fdb-9aaf-5fea2f885192)
- 위처럼 TPS가 집계되는 것을 확인할 수 있었다.

### 테스트 시나리오대로 테스트 진행하는 부분은 추후 작성 예정...