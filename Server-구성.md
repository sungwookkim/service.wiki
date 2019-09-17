# 서버 구성
<img src="https://i.ibb.co/vQxs46h/image.png" alt="image" border="0"><br>  
* **내용**  
모든 서버는 GCP를 이용하였으며 GCP의 load Balancer를 사용하였다.  
API Gateway는 NetFlix Oss의 Zuul을 Service Discovery는 Eureka 그리고 Client Side Load Balancing은 Ribbon을 사용하였다.  
Eureka는 클러스터링으로 구성되어있다.  
Session의 관리는 Spring Session Redis를 사용하며 DB는 기본적으로 MySQL를 사용한다.<br><br>
클라이언트의 요청을 제외한 API Server 간의 요청 및 API Gateway에서 API Server의 요청은 Service Discovery인 Eureka Server에 서버 정보를 질의를 하여 요청하게 된다.<br><br>
API Server들은 기본적으로 Spring boot를 사용하였다.

