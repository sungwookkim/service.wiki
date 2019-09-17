# 목차
* [서버 모니터링][serverMonitoring]
* [API Gateway][apiGateway]
  * [인증][auth]  
    [로그인][login]  
    [Token 검증][tokenValidate]
  * [Load Balancing][eureka]  
* [Service Discovery & Client Side Load Balancing][eureka&ribbon]
* [인증서버][authServer]
* [API Server][apiServer]

[servermonitoring]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#%EC%84%9C%EB%B2%84-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81
[apiGateway]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#api-gateway
[auth]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#%EC%9D%B8%EC%A6%9D
[login]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#%EB%A1%9C%EA%B7%B8%EC%9D%B8
[tokenValidate]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#token-%EA%B2%80%EC%A6%9D
[eureka]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#load-balancing
[eureka&ribbon]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#service-discovery--client-side-load-balancing
[authServer]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#%EC%9D%B8%EC%A6%9D%EC%84%9C%EB%B2%84
[apiServer]: https://github.com/sungwookkim/service/wiki/Server-%EC%84%A4%EB%AA%85#api-server
***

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

***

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
  - #### Token 저장 장소 설정  

    일반적으로 Token을 Cookie에 저장하는데 저장 장소에 유연성을 위해 저장 방법을 3가지로 구성했다.  
    (여기서 Session은 Spring Session과 Redis를 이용했다.)
      1. Access, Refresh Token 전부 Cookie에 저장.
      2. Access, Refresh Token 전부 Session에 저장.  
        - Session에 저장한 이유는 Cookie로 인해 외부로 노출 되는걸 방지하기 위해서이다.
      3. Access Token은 Cookie에 저장 Refresh Token은 Session에 저장.  
        - Refresh Token을 Session에 저장한 이유는 해당 Token을 가지고 새로운 Token을  
        발급 받을수 있기 때문에 Cookie로 인해 외부로 노출 되는걸 방지하기 위해서이다.

      application.yml에서 아래와 같이 설정으로 변경한다.        
    ```
    tokencontrol:
      token-control: "cookie"
    ```
    token-control에 값으로는
      * cookie : Token을 Cookie에 저장.
      * session : Token을 Session에 저장.
      * cookieSession : Access Token은 Cookie, Refresh Token은 Session에 저장.  
    
    총 3개의 값을 지정할 수 있다.  
### Token 검증
* **흐름도**  
<img src="https://i.ibb.co/34B9LcM/API-Gateway-Auth-Validate.png" alt="API-Gateway-Auth-Validate"><br>  
* **내용**  
Token에 대한 검증은 Auth Server에 요청하지 않고 API Gateway 내에서 처리한다.  
Token 검증 로직은 Spring Security Oauth에 Token 검증코드를 발췌하여 동일한 검증 처리를 한다.  
Auth Server에 요청을 하는 경우는 Token에 대한 검증 에러 중 Token이 만료되었을 경우에만 Token 재발급 요청 하는 경우이다.  
재발급 받은 Token은 [Token 저장 장소 설정](https://github.com/sungwookkim/service/wiki/Server-%EC%A0%95%EB%B3%B4#token-%EC%A0%80%EC%9E%A5-%EC%9E%A5%EC%86%8C-%EC%84%A4%EC%A0%95)에 따라 Token을 새로 저장하고
Header에 있는 기존 Token 값을 변경 후 Response Server로 요청한다.  
## Load Balancing
* **흐름도**  
<img src="https://i.ibb.co/Hr6gw2b/load.png" alt="load"><br>  
* **내용**  
요청에 대해서 Eureka Server에 질의한다. 
이때 Eureka Server에 Ribbon을 통해 Load Balancing이 이뤄지며 룰에 의해 요청에 맞는 Service를 응답한다.  

***

# Service Discovery & Client Side Load Balancing
* **어플리케이션**  
  NetFlix Oss Eureka & Ribbon
* **Dependency**
  <table>
    <tr>
        <th>이름</th>
        <td>Spring cloud Netflix</td>
        <th>버전</th>
        <td>2.1.1.RELEASE</td>
    </tr>
    <tr>
        <td colSpan="2">eureka(Service Discovery)</td>
        <td colSpan="2">1.9.8</td>
    </tr>
    <tr>
        <td colSpan="2">ribbon(Client Side Load Balancing)</td>
        <td colSpan="2">2.3.0</td>
    </tr>
  </table>  
* **구성**  
<img src="https://i.ibb.co/mTtgB8c/eureka.png" alt="eureka"><br>  
* **내용**  
서버들을 MSA로 구성하게 되면 서비스의 분산 떄문에 무수히 많은 API 서버들이 생성되게 된다.  
이렇게 생성된 API 서버들은 필요에 의해 서로 다른 API 서버들을 호출을 하여 하나의 프로세스를 처리한다.  
이때 다른 API 서버들을 호출하기 위해 서버 IP 혹은 Domain 그리고 Port들을 관리를 해줘야 하고 부하분산를 위해 Load Balancing을 도입 하려고 한다면 더더욱 많은 관리와 고려사항들을 고민하고설계해야 한다.  

  위와 같은 운영상의 고려사항과 문제점들을 해소하기 위해 NetFlix의 Eureka를 사용하였다.
  Eureka는 API 서버의 관리를 IP 혹은 Domain으로 하는게 아니라 Service 단위로 관리를 할 수 있게 해준다.  
  Service 단위로 관리가 되기 때문에 서로 다른 API 서버들을 호출 할 때에 IP나 Domain으로 호출을 하지 않고 API 서버의 Service명으로 호출을 한다.  
  그리고 이상이 있는 API 서버는 자동으로 해당 Service에서 제외 된다.  
  
  그리고 Load Balancing는 ribbon을 사용하였다. Service로 호출 하게 되면 ribbon이 Load Balancing 룰에 의해 Service로 그룹화 되어 있는 API 서버를 선별하여 API 서버를 알려주게 된다.  

***

# 인증서버
* **어플리케이션**  
  Spring Security
* **Dependency**
  <table>
    <tr>
        <th>이름</th>
        <th>버전</th>
    </tr>
    <tr>
        <td>spring-boot-starter-security</td>
        <td></td>
    </tr>
    <tr>
        <td>spring-security-oauth2</td>
        <td>2.3.5.RELEASE</td>
    </tr>
    <tr>
        <td>spring-security-jwt</td>
        <td>1.0.10.RELEASE</td>
    </tr>
  </table>  

***

# API Server
* **어플리케이션**  
  Spring boot
* **Dependency**
  <table>
    <tr>
        <th>이름</th>
        <th>버전</th>
    </tr>
    <tr>
        <td>spring-boot-starter-parent</td>
        <td>2.1.3.RELEASE</td>
    </tr>
    <tr>
        <td>spring-cloud-starter-sleuth</td>
        <td></td>
    </tr>
    <tr>
        <td>spring-boot-starter-actuator</td>
        <td></td>
    </tr>
    <tr>
        <td>spring-cloud-starter-netflix-eureka-client</td>
        <td></td>
    </tr>
    <tr>
        <td>spring-boot-starter-web</td>
        <td></td>
    </tr>
    <tr>
        <td>spring-boot-admin-starter-client</td>
        <td></td>
    </tr>
  </table>  
