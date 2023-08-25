# Grpc란?
## _구글이 최초로 개발한 오픈 소스 원격 프로시저 호출 시스템_

전송을 위해 HTTP/2 를 사용한다.
인터페이스 정의 언어로 프로토콜 버퍼를 사용하며 인증, 양방향 스트리밍 및 흐름 제어, 차단 및 비차단 바인딩, 취소 및 타임아웃 등의 기능을 제공한다.
바이너리 데이터를 송수신 하기 때문에 기존의 Rest Api에 비해 빠르고 효율적이다.
하지만, HTTP/2를 사용하기 때문에 client에서 HTTP/2를 지원하지 않는다면 사용할 수 없다.

## Protocol Buffers(.proto)

- Protocol buffers는 구조화(structured)된 데이터를 직렬화(serialization)하기 위한 프로토콜
- .proto 파일에 protocol buffer 메세지 타입을 정의
- XML에 비해 파일 크기가 작고, 속도가 빠르다


간단한 gradle 프로젝트를 만든 후, 아래와 같은 proto buffer를 정의하는 proto 파일을 만들고 빌드하여 .jar 파일을 만들어 사용하고자 하는 프로젝트에 .jar 파일을 포함하여 사용할 수 있다.

.jar 파일을 빌드하여 직접 모든 프로젝트에 포함하기엔 버전관리도 쉽지 않고, 귀찮은 점이 많기 때문에 github에 배포한 이후 build.gradle에 포함하여 사용하도록 하는것이 편리하다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/17860a24-a00f-4c4b-b4ba-50dc1fc85af3)


SayHello라는 rpc를 정의한다. HelloRequest를 보내고, HelloReply를 받는다. HelloRequest는 name이라는 string 타입을 둔다. 이 proto 파일을 포함하는 gradle 프로젝트를 빌드하여 github에 배포한 이후에 build.gradle에 dependency를 포함하여 주면 option에서 설정한 package 경로로 추가하여 사용할 수 있다.
위의 예시를 바탕으로 BookList를 조회하는 API를 Order에서 grpc를 통해 호출해 보면 다음과 같이 사용할 수 있다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/779f84e4-7c53-4481-b884-b4573dc1266e)


order 서버로 테스트 요청이 들어오게 되면 BookListRequest라는 request를 book 서버에 보내고, BookListResponse를 받게 된다. 여기서 optional 키워드는 값이 비어있을 수 있다는 뜻이다. repeated는 값이 반복될 수 있음, 즉 List를 의미한다.

grpc를 사용하기 위해서 client쪽의 service와, server쪽의 service 정의가 필요하다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/ab52e1d0-ac3c-430f-8718-e88ed9f71014)

![image](https://github.com/ssu-commerce/book-server/assets/85390127/02f2e758-5443-4652-a561-b6b2e00f4018)
![image](https://github.com/ssu-commerce/book-server/assets/85390127/4ff7ffda-02df-4dd4-8d22-1b3aabcff693)


server쪽에서는 book list를 조회하여 그 내용을 grpc로 전송한다. 이전에 proto 파일에서 정의했던 이름이 GetBookListGrpc를 상속받아 구현하게 된다.
client쪽에서는 stub을 사용한다. stub은 StubComplier가 IDL을 기반으로 언어에 맞는 코드를 생성하며, Parameter 객체를 Message로 Marshalling/Unmarshalling하는 레이어이다. 서버와 클라이언트는 서로 다른 주소 공간을 사용 하므로 함수 호출에 사용된 매개 변수를 꼭 변환해줘야한다. 그렇지 않으면 메모리 매개 변수에 대한 포인터가 다른 데이터를 가리키게 된다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/314a4101-cffc-40d1-8058-5904816ea364)
위 사진은 order 서버로 GET요청을 보내면, grpc 통신을 통해 book에서 받아온 데이터를 보여주는 예시이다.

아래의 사진들은 ngrinder를 이용하여 테스트한 결과이다. Vuser per agent 값, 즉 트래픽을 증가시켜가며 비교한 결과이다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/fe172ca4-0d09-4e73-8ef5-37353390539a)
grpc, Vuser per agent : 1

![image](https://github.com/ssu-commerce/book-server/assets/85390127/db80ff87-4e0a-4f42-a1eb-433463b2c592)
feign client, Vuser per agent : 1

![image](https://github.com/ssu-commerce/book-server/assets/85390127/5a805f83-f039-4fff-89ab-0e13c8cfb38d)
grpc, Vuser per agent : 102

![image](https://github.com/ssu-commerce/book-server/assets/85390127/9ea7a9ab-3d04-4493-8a2c-95e40b621991)
feign client, Vuser per agent : 102

![image](https://github.com/ssu-commerce/book-server/assets/85390127/4fe54f73-f666-448e-ad88-230456c21c16)
grpc, Vuser per agent : 1000

![image](https://github.com/ssu-commerce/book-server/assets/85390127/59315747-4f70-42e5-b307-22fa49d3bb4c)
feign client, Vuser per agent : 1000

![image](https://github.com/ssu-commerce/book-server/assets/85390127/b661c225-4137-4c5d-8562-18cb12aca074)
grpc, Vuser per agent : 3000(MAX)

![image](https://github.com/ssu-commerce/book-server/assets/85390127/91d9f297-8892-4a45-862c-a4a0de34ad70)
feign client, Vuser per agent : 3000(MAX)

위의 결과를 TPS와 MTT(Mean Test Time) 결과를 기준으로 비교해 보면 다음과 같다.
![image](https://github.com/ssu-commerce/book-server/assets/85390127/be2d0edf-c2f9-4089-acf1-5e3aa1717855)


둘 다 Vuser per agent 값이 102 였을 때 가장 효율적으로 동작하는듯 보였다. 값이 너무 올라가면 오히려 효율성이 감소하였다.
또한, 모든 지표에서 grpc가 feign client에 비해 TPS 는 높고, 응답 시간은 짧은 것을 확인할 수 있다.


# 쿠버네티스 pod의 Grpc 통신
네이버 클라우드 플랫폼의 쿠버네티스 서비스에서 grpc 통신을 테스트해 보았다.
금방 적용할 수 있을 거라고 생각했지만, 10시간이 넘도록 삽질한 이후에 결과를 알게 되었다.
우선, feign client 적용은 쉬웠다. 다음과 같이 정의되어 있는 Feign Client의 interface에 url만 수정해 주었더니 정상 동작하였다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/bd9a8b5f-34f6-41c0-b93e-9c8b58de1616)

현재 Vault를 사용하고 있기 때문에, url 값을 주입받아 사용하면 편리하게 사용할 수 있을 것 같다는 생각이 들었다.

다음으로, grpc 서버측의 application.yml 파일을 수정하였다. localhost를 사용중인 쿠버네티스의 서비스로 바꾸어 줬다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/4a99b5dc-2619-493b-b63d-88495a8d053d)

하지만, 다음과 같은 에러가 발생하였다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/ea5a8515-6c22-4a11-ad14-a344fd04a7df)

처음에는 address의 문제인 줄 알고, port를 바꿔도 보고, url을 dns나 ip로 바꿔보면서 계속했지만, 문제는 바뀌지 않았다.
10시간의 삽질 끝에, 결국 찾아낸 실마리는 위의 에러 로그에 있는 (io.grpc.ClientStreamTracer$InternalLimitedInfoFactory) 이 내용이였다. 
해당하는 내용을 검색해 보니, build.gradle에 io.grpc:grpc-core 에 대한 의존성이 필요한 것을 알게 되어 추가하였다.
로컬에서는 해당 의존성을 추가하지 않아도 정상적으로 동작되어 몰랐지만, 실제 쿠버네티스 환경에서 사용하기 위해서는 저 의존성이 필요한 듯 하다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/67997d39-9a8f-4f84-97dd-b7be707bf022)
![image](https://github.com/ssu-commerce/book-server/assets/85390127/7800b5db-6dbb-4040-b792-3a9d6042eeeb)

위의 결과를 보면 제대로 grpc가 호출되어 결과가 나오는 것을 확인할 수 있었다.
생각보다 너무 오랜 시간동안 삽질했지만, 여러가지 많은 생각과 고민을 해볼 수 있던 시간이였다.