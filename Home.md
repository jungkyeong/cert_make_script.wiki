## 인증서 교환 flow

1. CA 개인키 생성
2. CA 인증서 서명 정보 입력
3. CA 인증서를 self sign하여 생성

4.1안. 자체 서명용 (브랜치명: Self_sign)
- 서명 주체들이 각 CSR(인증 서명 요청서)를 통해 위와 같은 방식으로 self sign하여 생성
  (CA에 의해 서명된 것이 아닌 Self Sign 된 것이기 때문에 인증서를 검증하는 SSL_CTX_set_verify_depth는 생략되거나 CA의 체인 수가 0으로 설정)
  (대신 Self sign한 것은 대신 인증서를 사용자 비밀번호를 넣어서 암호화 하는 방법이 있긴 함)

4.2안. CA 서명용 (브랜치명: CA_Sign)
- 루트CA(최상위 인증기관)에서 생성한 인증서를 기반으로 서버 및 클라이언트 인증서들을 생성
  (현재는 중간 체인이 없으니 SSL_CTX_set_verify_depth에 1로 설정)
   

5. 생성한 인증서 및 개인키들을 각각 서버, 클라이언트에 발급(수동)


### 참고 
1. 스크립트 상 차이점(개인키 생성)
* CA 검증 시는 비밀번호 미입력, 셀프 싸인 때는 스크립트 사용자가 직접 비밀번호 입력
_* -openssl genrsa -out CA/ca.key 2048_
_* +openssl genrsa -aes128 -out CA/ca.key 2048_

2. 스크립트 상 차이점(인증서 서명)
* CA 검증 시는 CA 인증서가 서명에 포함되지만 셀프 싸인 때는 자신의 개인키를 사용하여 서명
`* -openssl x509 -req -days 365 -in server/server.csr -CA CA/ca.crt -CAkey CA/ca.key -CAcreateserial -out server/server.crt -sha256`
`* +openssl x509 -req -days 365 -in server/server.csr -signkey server/server.key -out server/server.crt`



