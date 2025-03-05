# SW 아키텍처

### Layered 패턴
Backend 서버를 Web Layer, Service Layer, Repository Layer의 3개의 계층으로 분리하여 적용한다.  
3계층 Layered Architecture를 선택한 이유는 다음과 같다.
1. Backend와 연결된 곳이 Frontend와 database 뿐이다.
2. 주요 기능이 계층을 나누어 관리할 만큼 복잡하지 않다.
3. 주요 기능과 외부 연결(frontend, database)에 필요한 계층을 분리하여 단일 책임 원칙을 지킬 수 있도록 한다.

각 계층의 역할은 다음과 같다.
- Web Layer는 frontend와 통신하며 http 요청을 dto로 전환하여 Service Layer에 전달한다.
- Service Layer는 dto를 전달 받아 주요 기능을 수행하여 이를 Entity로 전환하여  Repository Layer에 전달한다.
- Repository Layer는 해당 Entity를 database에 전달한다.

![이미지](https://github.com/beyond-sw-camp/be12-3rd-Mr.Krabs-Across-The-Pacific/blob/develop/images/software%20architecture%20detail.png)

### DTO 사용
DTO는 HTTP요청, 응답을 보내는 형식을 정의한다.  
Database에 저장하는 Entity와 분리하며 HTTP요청, 응답의 추상화를 위하여 작성한다.
HTTP Request DTO는 POST요청 시 Body를 구현하며 각 구현 객체에 따라 DTO를 분리하여 작성한다.  
HTTP Response DTO는 일관적인 응답을 위해서 BaseResponse를 구현하여 성공여부, 응답코드, 응답 메시지, 본문의 값을 언제나 보낼 수 있도록 한다.  
성공 응답은 Controller에서, 실패 응답은 ExceptionHandler에서 보내도록 한다.