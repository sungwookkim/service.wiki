# 목차
* [서버 모니터링][serverMonitoring]
* [API Gateway][apiGateway]
  * [인증][auth]  
    [로그인][login]

[servermonitoring]: https://github.com/sungwookkim/service/wiki/Server-%EC%A0%95%EB%B3%B4/_edit#%EC%84%9C%EB%B2%84-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81
[apiGateway]: https://github.com/sungwookkim/service/wiki/Server-%EC%A0%95%EB%B3%B4/_edit#api-gateway
[auth]: https://github.com/sungwookkim/service/wiki/Server-%EC%A0%95%EB%B3%B4/_edit#%EC%9D%B8%EC%A6%9D
[login]: https://github.com/sungwookkim/service/wiki/Server-%EC%A0%95%EB%B3%B4/_edit#%EB%A1%9C%EA%B7%B8%EC%9D%B8

# 서버 모니터링
* **어플리케이션**  
  Spring Boot Admin
* **Dependency**
  <table>
    <tr>
        <th>이름</th>
        <th>버전</th>
    </tr>
    <tr>
        <td>spring-boot-admin-starter-server</td>
        <td>2.1.4</td>
    </tr>
  </table>
* **구성**  
<img src="https://i.ibb.co/YpdH3Rm/Spring-Admin.png" alt="Spring Boot Admin" /><br>  
* **내용**  
WAS 서버에 대한  
  * Thread
  * Java Memory
  * 서버 상태
  * Log
  * Http Traces
  * JVM
  * Configuration Propertiese  
  * 그 외..

  등에 대한 모니터링을 할 수 있다.
# API Gateway
* **어플리케이션**  
  NetFlix Oss Zuul
* **Dependency**
  <table>
    <tr>
        <th>이름</th>
        <td>Spring cloud Netflix</td>
        <th>버전</th>
        <td>2.1.1.RELEASE</td>
    </tr>
    <tr>
        <td colSpan="2">Zuul</td>
        <td colSpan="2">1.3.1</td>
    </tr>
  </table>
* **구성**  
<img src="https://i.ibb.co/mXXsnpV/Zuul-Server.png" alt="Zuul-Server"/><br>
* **내용**  
사용자의 요청과 API Server 가운데서 요청과 응답을 제어하는 서버.  
주요기능으로는 인증, 로깅, 로드 밸런싱, 공통 처리, 메세지 포맷 변환 및 프로토콜 변환 등 그 외 많은 역할을 할 수 있다.  
현재는 인증, 로드 밸런싱 기능만 추가 되어 있다.  
인증은 Spring Security Oauth 기반의 서버와 연동 하고 로드 밸런싱은 Netflix Oss의 Euraka, Ribbon을 사용하고 있다.  
## 인증  
### 로그인
* **흐름도**  
<img src="https://i.ibb.co/qJW1XYQ/Auth-Server-Auth-Login.png" alt="Auth-Server-Auth-Login"/><br>  
* **내용**  
로그인 시도를 하게 되면 
  1. API Gateway가 Auth Server에 로그인에 대한 검증을 요청.
  2. Auth Server는 API Gateway에게 실패 혹은 정상 응답.

  API Gateway는 Auth Server로부터 받은 응답을 가지고  
  * 실패면 그 상태로 사용자에게 실패 응답.
  * 성공이면 요청한 URI를 Member Server로 요청해서 응답 받은걸 사용자에게 보내준다.
* **비고**  
  - **Token 저장 장소 설정**  

    일반적으로 Token을 Cookie에 저장하는데 저장 장소에 유연성을 위해 저장 방법을 3가지로 구성했다.  
    (여기서 Session은 Spring Session과 Redis를 이용했다.)
      1. Access, Refresh Token 전부 Cookie에 저장.
      2. Access, Refresh Token 전부 Session에 저장.  
        - Session에 저장한 이유는 Cookie로 인해 외부로 노출 되는걸 방지하기 위해서이다.
      3. Access Token은 Cookie에 저장 Refresh Token은 Session에 저장.  
        - Refresh Token을 Session에 저장한 이유는 해당 Token을 가지고 새로운 Token을  
        발급 받을수 있기 때문에 Cookie로 인해 외부로 노출 되는걸 방지하기 위해서이다.