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

syntax = "proto3";

option java_multiple_files = true;
option java_package = "com.ssu.commerce.grpc";
option java_outer_classname = "HelloWorldProto";


service Simple {
  rpc SayHello (HelloRequest) returns (HelloReply) {
  }
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}

SayHello라는 rpc를 정의한다. HelloRequest를 보내고, HelloReply를 받는다. HelloRequest는 name이라는 string 타입을 둔다. 이 proto 파일을 포함하는 gradle 프로젝트를 빌드하여 github에 배포한 이후에 build.gradle에 dependency를 포함하여 주면 option에서 설정한 package 경로로 추가하여 사용할 수 있다.
위의 예시를 바탕으로 BookList를 조회하는 API를 Order에서 grpc를 통해 호출해 보면 다음과 같이 사용할 수 있다.


syntax = "proto3";

import "google/protobuf/timestamp.proto";

option java_multiple_files = true;
option java_package = "com.ssu.commerce.order.grpc";

service GetBookList {
  rpc GetBookList (BookListRequest) returns (BookListResponse) {

  }
}

message BookListRequest {
  optional string title = 1;
  optional int64 categoryId = 2;
  int32 pageNumber = 3;
  int32 pageSize = 4;
}

message BookListResponse {
  repeated BookDto bookList = 1;
}

message BookDto {
  int64 id = 1;
  string title = 2;
  string content = 3;
  string writer = 4;
  int64 price = 5;
  optional int64 ownerId = 6;
  optional google.protobuf.Timestamp publishDate = 7;
  string isbn = 8;
  int64 maxBorrowDay = 9;
  int64 categoryId = 10;
}

order 서버로 테스트 요청이 들어오게 되면 BookListRequest라는 request를 book 서버에 보내고, BookListResponse를 받게 된다. 여기서 optional 키워드는 값이 비어있을 수 있다는 뜻이다. repeated는 값이 반복될 수 있음, 즉 List를 의미한다.

grpc를 사용하기 위해서 client쪽의 service와, server쪽의 service 정의가 필요하다.
@Service
public class GrpcClientService {

    @GrpcClient("getBookList")
    private GetBookListGrpc.GetBookListBlockingStub grpcStub;

    public BookListResponse sendMessageToGetBookList(final int id, final int size) {
        BookListResponse response =  this.grpcStub.getBookList(BookListRequest.newBuilder().setPageNumber(id).setPageSize(size).build());
        return response;
    }
}

@GrpcService
@Slf4j
public class GrpcServerService extends GetBookListGrpc.GetBookListImplBase {

    @Autowired
    private BookService bookService;

    @Override
    public void getBookList(BookListRequest request, StreamObserver<BookListResponse> responseObserver) {

        Page<BookDto> dto = bookService.getBookList(
                GetBookListParamDto.builder()
                        .pageable(
                                PageRequest.of(request.getPageNumber(), request.getPageSize())
                        ).build()
        );

        List<com.ssu.commerce.order.grpc.BookDto> grpcDtoList = new ArrayList<>();

        for (BookDto list : dto.getContent()) {
            grpcDtoList.add(
                    com.ssu.commerce.order.grpc.BookDto.newBuilder()
                            .setId(list.getId())
                            .setTitle(list.getTitle())
                            .setContent(list.getContent())
                            .setWriter(list.getWriter())
                            .setPrice(list.getPrice())
                            .setIsbn(list.getIsbn())
                            .setMaxBorrowDay(list.getMaxBorrowDay())
                            .setCategoryId(list.getCategoryId())
                            .build()
            );
        }

        responseObserver.onNext(
                BookListResponse.newBuilder()
                        .addAllBookList(
                                grpcDtoList
                        )
                .build()
        );
        responseObserver.onCompleted();
    }
}

server쪽에서는 book list를 조회하여 그 내용을 grpc로 전송한다. 이전에 proto 파일에서 정의했던 이름이 GetBookListGrpc를 상속받아 구현하게 된다.
client쪽에서는 stub을 사용한다. stub은 StubComplier가 IDL을 기반으로 언어에 맞는 코드를 생성하며, Parameter 객체를 Message로 Marshalling/Unmarshalling하는 레이어이다. 서버와 클라이언트는 서로 다른 주소 공간을 사용 하므로 함수 호출에 사용된 매개 변수를 꼭 변환해줘야한다. 그렇지 않으면 메모리 매개 변수에 대한 포인터가 다른 데이터를 가리키게 된다.

![image](https://github.com/ssu-commerce/book-server/assets/85390127/314a4101-cffc-40d1-8058-5904816ea364)
위 사진은 order 서버로 GET요청을 보내면, grpc 통신을 통해 book에서 받아온 데이터를 보여주는 예시이다.
