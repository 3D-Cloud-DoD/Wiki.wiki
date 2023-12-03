## AWS 람다(Lambda) : 서버리스 컴퓨팅 상품  

## 장점
1. 비용절감  
필요할때만 함수가 호출, 람다함수의 요청 수와 람다코드의 실행시간에 요금 부과  
2. 인프라 운영관리 부담절감  
성능이나 보안 등 서버 자체의 관리는 AWS가 알아서 해주기 때문에 운영관리 부담이 줄어듬
3. 빠른 개발 배포  
AWS에서 많은 기능을 제공해주고 있어서 API연동이 쉬우며 배포방법도 간단함
4. AWS 서비스와 연동이 용이

## 단점
1. 리소스 제한  
메모리(최대 10GB), 처리시간(최대 900초)로 제한
2. Stateless  
람다는 함수가 호출되면 새로운 컨테이너를 띄우는 방식이기 때문에 별도의 상태를 저장하지 않음 --> db connection을 유지하는 것 같은 기능은 수행하지 못함
3. ColdStart  
오랫동안 사용하지 않고 있을 경우 잠시 컴퓨팅파워를 끔 --> 다시 실행할때 컨테이너를 띄우기 위해 서버가 켜지고 환경을 구성하기 위해 약간의 딜레이 발생
4. 동시성 제한  
동시에 실행할 수 있는 람다함수의 개수는 최대 1000개로 제한  
  
## 람다 함수 간단 예제  
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/54e0c6a0-8fb1-4136-8be2-944f9ac7a966)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/3cdd7455-0f9a-46e0-b490-f6764d8a4efc) 
### 런타임 : 프로그래밍 언어 선택  
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/d15879af-e1e4-44d3-b012-a4ea13fb7cda)
### 람다를 실행하면 Exports.handler 메소드가 호출되어 코드가 실행 되는 형식(런타임에 따라서 코드 형태는 다를 수 있음)  
***

## Lambda 함수 구성(Node.js 버전)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/de5d33e6-8517-41dc-971d-48cfb5872913)
### * 여기서 myHandler는 Lambda 함수의 이름이 된다  
### * event 객체는 이 Lambda를 트리거 한 이벤트에 대한 모든 정보를 포함한다.예를들어 이벤트가 HTTP 요청인 경우, 해당 HTTP 요청에 대한 모든 정보가 들어 있다.  
### * context 객체는 Lambda 함수가 실행되는 런타임에 대한 정보를 포함한다.  
### * Lambda 함수 내부에서 모든 작업을 수행한 후에는 그에 대한 결과(또는 오류)와 함께 callback 함수를 호출하고 이를 AWS가 HTTP 요청에 대한 응답으로 처리한다.  

***
## 람다 함수 실행  
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/ff936b9d-1fed-435c-9f69-4129d1370053)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/c9911e24-e028-4790-b59d-c4bc6b3e67f1)  
### 이벤트는 람다함수에 보내고 싶은 값을 전달할 값을 세팅 하는곳(Event 파라미터로 들어감)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/caf7eff5-d102-4786-bc8e-c10e25cbf29a)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/d04b3bea-0ce9-4646-86d5-78355d9e8143)
### 테스트 탭에서 로그 확인
***
## 외부 코드 업로드  
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/dad80799-d9c7-4380-b17f-dd23a7744c22)

***
## 디버깅  
위에서 출력된 로그는 콘솔용이라 서비스와 연동한 람다함수의 로그를 보고 싶다면 CloundWatch에서 확인
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/6d6143fb-ce90-4ce3-ad02-b71e7c2fb6c0)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/7788b7c5-2870-4e89-80a3-e9b2aa654537)
![image](https://github.com/3D-Cloud-DoD/Wiki/assets/132136249/55f7fc5a-8e76-420a-9745-853411120fdd)
### 코드를 수정하고 저장하면 새로운 로그스트림이 생기지만 수정 없이 같은 람다를 여러번 실행시키면 하나의 로그스트림 안에서 여러개 쌓인다.
출처 : [람다 개념 & 사용법](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-%EB%9E%8C%EB%8B%A4Lambda-%EA%B0%9C%EB%85%90-%EC%9B%90%EB%A6%AC#aws_lambda)