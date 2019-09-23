팁 : 저장소에 코드들을 편하게 보고자 한다면 크롬에서 octotree 확장 프로그램을 설치하면 화면 왼쪽에 트리형태로 코드들을 볼 수 있다.  
# 목차
* [api][api]
* [default][default]
* [server][server]
* [template][template]
* [web][web]

[api]: https://github.com/sungwookkim/service/wiki/Package-%EC%84%A4%EB%AA%85#api
[default]: https://github.com/sungwookkim/service/wiki/Package-%EC%84%A4%EB%AA%85#default
[server]: https://github.com/sungwookkim/service/wiki/Package-%EC%84%A4%EB%AA%85#server
[template]: https://github.com/sungwookkim/service/wiki/Package-%EC%84%A4%EB%AA%85/_edit#template
[web]: https://github.com/sungwookkim/service/wiki/Package-%EC%84%A4%EB%AA%85#web
***

# api
* **[api](https://github.com/sungwookkim/service/tree/master/template/api.template)**  
실질적으로 api들의 서비스 기능들을 구현하는 패키지로 크게 controller, domain, service로 나누어진다. boot를 시작하는 Application 관련 클래스나 메소드는 존재하지 않으며 web을 제외한 순수 api 로직들로만 구성된다.  
  * **controller**  
일반적으로 사용하는 controller와 동일한 기능을 한다.
  * **domain**  
DB와 관련된 기능을 담당하며 기본적으로는 JPA를 사용한다.
    * **entity**  
JPA의 엔티티 클래스 패키지
    * **infra**  
서비스의 비지니스 로직들을 구현하는 패키지  
entity 패키지의 엔티티 클래스에서 해당 패키지에 구현한 클래스들을 사용한다.
    * **repo**  
JPA의 영속성을 관리하는 패키지  
실질적으로 DB에 저장, 조회, 수정, 삭제 하는 역활을 한다.
      * **command**  
JPA의 저장, 수정, 삭제나 그 외 저장, 수정, 삭제에 관련된 작업을 담당하는 패키지
      * **read**  
JPA의 조회나 그 외 조회, 읽기에 관련된 작업을 담당하는 패키지
    * **service**  
트랜잭션을 관리하는 패키지  
infra 패키지의 서비스 비지니스 로직이 구현된 클래스들을 사용하는 entity 패키지의 엔티티 클래스를 사용한다.  
      * **command**  
JPA의 저장, 수정, 삭제나 그 외 저장, 수정, 삭제의 트랜잭션에 관련된 작업을 담당하는 패키지  
      * **read**  
JPA의 조회나 그 외 조회, 읽기에 관련된 트랜잭션을 담당하는 패키지
  * **prop**  
API 서버에 관련된 서버 설정 및 프로퍼티를 담당하는 패키지
    * **API 서버에 관련된 Java Config 패키지**  
패키지 네이밍 규칙이 공통화 되어지 있지 않으며 서버에 관련된 설정을 Java Config로 구성한다.
      * **db**  
사용할 DB 접속정보를 담당하는 패키지
      * **jpa**  
JPA와 관련된 설정을 담당하는 패키지
      * **prop**  
프로퍼티들을 로드 시켜주는 패키지
        * **db**  
DB 관련 프로퍼티들을 로드 시켜주는 패키지
        * **resourcesConfig**  
HttpSecurity 객체와 관련된 설정을 하는 패키지  
기본적으로 API URI에 대한 권한 설정 클래스를 구현한다.  
        * **server**  
API 개발 내에서 사용할 개발 프로퍼티를 로드 하는 패키지
    * **API 서버에 관련된 프로퍼티 파일 모음 패키지**  
      * [참조] : https://github.com/sungwookkim/service/tree/master/template/api.template/api.prop/src/main/resources/properties
***

# default  
* **[default](https://github.com/sungwookkim/service/tree/master/default)**  
공용으로 사용되는 클래스들의 패키지  
  * **entity**  
공용으로 사용되는 엔티티 클래스 패키지(JPA와는 무관함.)
  * **prop**  
Java Config 프로퍼티와 관련된 공용 클래스 주로 추상 클래스나 공통 클래스들로 되어있다.
  * **util**  
범용적으로 사용하는 util 클래스 패키지
***

# server  
* **[server](https://github.com/sungwookkim/service/tree/master/server)**  
API 서버와는 무관한 어플리케이션성 Server들의 패키지.  
spring admin, eureka, zuul등의 서버들이 해당 패키지내에 위치해있다.
  * **admin**  
spring admin 서버  
  * **eureka**  
eureka 서버  
  * **zuul**  
zuul 서버
***

# template  
* **[template](https://github.com/sungwookkim/service/tree/master/template)**  
API 프로젝트를 만들기 위한 API 템플릿 프로젝트.  
신규로 프로젝트를 생성하는 경우 해당 프로젝트를 참고하여 생성하면 된다.
  * **api.template**  
api에 관련된 기본적인 구조들이 만들어져있는 패키지.  
api.template를 참고하여 생성할 프로젝트는 api 프로젝트 내에 자식 프로젝트로 생성한다.  
  * **web.template**  
web에 관련된 기본적인 구조들이 만들어져있는 패키지.  
web.template를 참고하여 생성할 프로젝트는 web 프로젝트 내에 자식 프로젝트로 생성한다.  
***

# web  
* **[web](https://github.com/sungwookkim/service/tree/master/web)**  
API의 웹서버들의 모음 패키지이다.  
api 패키지들을 디펜더시 하여 api 서비스를 사용한다.  
web과 api 패키지를 나눠서 api를 디펜더시 하는 형식으로 구성한 이유는 단일 서비스로 서버들을 사용하게 되면 하드웨어적으로 많은 소모가 될 수 있으므로 하나의 웹서버에 다양한 서비스를 디펜더시 하면서 하드웨어의 소모를 최소화 하기 위한 목적이다.
