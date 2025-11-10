Client (CalculatorClient) : 사용자 입력을 읽어 TCP 소켓으로 서버에 전송하고 응답을 출력한다.

Server (CalculatorServer) : ServerSocket으로 요청을 수락하고 Thread Pool을 이용해 각 클라이언트를 별도 스레드에서 처리한다.

ClientHandler : 연결된 클라이언트의 입출력을 관리하며, Protocol.handle()을 호출해 응답 문자열을 생성한다.

Protocol : 요청 문자열을 분석하고 사칙연산을 수행하며 예외 상황을 코드화한다.

Config : server_info.dat 파일에서 서버 주소와 포트를 읽는다. 파일이 없으면 localhost:12345 를 기본값으로 사용한다.

흐름
Client → TCP → Server(Main) → Thread Pool → ClientHandler → Protocol