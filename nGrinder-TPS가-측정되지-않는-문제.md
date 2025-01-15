
## TPS가 측정되지 않는다.

![Pasted image 20250114182921](https://github.com/user-attachments/assets/a0f3b338-18c5-4c8a-9b59-ec8729906ed3)
- 테스트 시나리오를 작성하고, 테스트에 필요한 API로 요청을 보냈는데 TPS가 측정되지 않는 문제가 발생했다. 

메인페이지 입장 시나리오 Groovy 스크립트트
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
        test.record(this, "test")  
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

- 사용하는 Groovy 스크립트 인데 `주춤주춤` 메인 페이지에 입장할 때 사용하는 API들을 사용하는 시나리오이다. 




nGrinder가 기본적으로 생성해는 Groovy  스크립트
```groovy
import static net.grinder.script.Grinder.grinder
import static org.junit.Assert.*
import static org.hamcrest.Matchers.*
import net.grinder.script.GTest
import net.grinder.script.Grinder
import net.grinder.scriptengine.groovy.junit.GrinderRunner
import net.grinder.scriptengine.groovy.junit.annotation.BeforeProcess
import net.grinder.scriptengine.groovy.junit.annotation.BeforeThread

// import static net.grinder.util.GrinderUtils.* // You can use this if you're using nGrinder after 3.2.3
import org.junit.Before
import org.junit.BeforeClass
import org.junit.Test
import org.junit.runner.RunWith

import org.ngrinder.http.HTTPRequest
import org.ngrinder.http.HTTPRequestControl
import org.ngrinder.http.HTTPResponse
import org.ngrinder.http.cookie.Cookie
import org.ngrinder.http.cookie.CookieManager

/**
 * A simple example using the HTTP plugin that shows the retrieval of a single page via HTTP.
 *
 * This script is automatically generated by ngrinder.
 *
 * @author admin
 */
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
        test.record(this, "test")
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
    public void test(){
        HTTPResponse response = request.GET("http://juchumjuchum.site/api/user/theme", params)

        if (response.statusCode == 301 || response.statusCode == 302) {
            grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)
        } else {
            assertThat(response.statusCode, is(200))
            if (response.statusCode != 200) {
                grinder.logger.warn("Warning. The response may not be correct. The response code was {}.", response.statusCode)
            }
        }
    }
}

```

![Pasted image 20250115154255](https://github.com/user-attachments/assets/f2b643b4-44b4-47bc-a2eb-c9034cdc8061)
- nGrinder에서 기본으로 생성해주는 스크립트 코드를 사용해서, 테스트를 진행할 경우 이처럼 TPS가 집계되는 것을 확인할 수 있어 
- 내가 작성한 스크립트와 기본 스크립트를 비교해보자

### 문제 원인

- 스크립트를 비교해본 결과 문제 원인을 알 수 있었다.
```groovy
    @BeforeThread
    public void beforeThread() {
        test.record(this, "test")
        grinder.statistics.delayReports = true
        grinder.logger.info("before thread.")
    }

```

- `beforeThread`부분을 확인해보면 test.record()메소드로 기록할 메소드 명을 명시해주는 것을 확인할 수 있는데, 내가 작성한 코드에서 이부분을 빠트렸다.
- 사용하는 test메소드명들을 명시해주는 형식으로 바꾸면 될거 같다고 판단했다.

## 문제 해결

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

- 위 스크립트처럼 `BeforeThread` 에서 record메소드에 test에서 사용하는 메소드들을 모두 명시해주었다. 

![Pasted image 20250115160650](https://github.com/user-attachments/assets/c8345b41-542b-4ced-bae6-f9fd567a77fe)