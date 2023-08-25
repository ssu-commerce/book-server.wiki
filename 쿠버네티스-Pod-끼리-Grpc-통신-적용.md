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