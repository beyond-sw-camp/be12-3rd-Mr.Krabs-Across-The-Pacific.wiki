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
