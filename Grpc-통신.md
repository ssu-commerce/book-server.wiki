# Grpc란?
## _구글이 최초로 개발한 오픈 소스 원격 프로시저 호출 시스템_

전송을 위해 HTTP/2 를 사용한다.
인터페이스 정의 언어로 프로토콜 버퍼를 사용하며 인증, 양방향 스트리밍 및 흐름 제어, 차단 및 비차단 바인딩, 취소 및 타임아웃 등의 기능을 제공한다

## Protocol Buffers(.proto)

- Protocol buffers는 구조화(structured)된 데이터를 직렬화(serialization)하기 위한 프로토콜
- .proto 파일에 protocol buffer 메세지 타입을 정의
- XML에 비해 파일 크기가 작고, 속도가 빠르다


간단한 gradle 프로젝트를 만든 후, 아래와 같은 proto buffer를 정의하는 proto 파일을 만들고 빌드하여 .jar 파일을 만들어 사용하고자 하는 프로젝트에 .jar 파일을 포함하여 사용할 수 있다.
https://github.com/ssu-commerce/book-server/pull/19/files#diff-5ab77736f2a2296b08772d13a5a54c1e9d584d88955a8dd2f23c4bd87f514e2e

.jar 파일을 빌드하여 직접 모든 프로젝트에 포함하기엔 버전관리가 쉽지 않고, 매번 빌드하여 포함시켜줘야 하기 때문에 github에 배포한 이후 build.gradle에 포함하여 사용하도록 하는것이 편리하다.