요청(Request)
형식 : <OP> <A> <B> (한 줄 전송, 공백 구분)
OP : ADD, SUB, MUL, DIV
A, B : 숫자(double)
특수 명령 : QUIT

응답(Response)
성공 : 200 <RESULT>
오류 : 400 <ERROR_CODE>
종료 : 221 BYE

오류 코드
DIV_BY_ZERO – 0으로 나눔
NOT_A_NUMBER – 숫자 형식 오류
UNKNOWN_OP – 지원 하지 않는 연산자
TOO_FEW_ARGS – 인자 부족
TOO_MANY_ARGS – 인자 초과
BAD_REQUEST – 일반적인 형식 오류