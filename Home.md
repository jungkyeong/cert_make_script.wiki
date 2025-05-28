## 인증서 교환 flow

1. CA 개인키 생성
2. CA 인증서 서명 정보 입력
3. CA 인증서를 self sign하여 생성

4.1안. 자체 서명용 (main 브랜치)
- 서명 주체들이 각 CSR(인증 서명 요청서)를 통해 위와 같은 방식으로 self sign하여 생성
  (CA에 의해 서명된 것이 아닌 Self Sign 된 것이기 때문에 인증서를 검증하는 SSL_CTX_set_verify_depth는 생략되거나 CA의 체인 수가 0으로 설정)
  (대신 Self sign한 것은 대신 인증서를 사용자 비밀번호를 넣어서 암호화 하는 방법이 있긴 함)

4.2안. CA 서명용 (CA_Sign 브랜치)
- 루트CA(최상위 인증기관)에서 생성한 인증서를 기반으로 서버 및 클라이언트 인증서들을 생성
  (현재는 중간 체인이 없으니 SSL_CTX_set_verify_depth에 1로 설정)
   

5. 생성한 인증서 및 개인키들을 각각 서버, 클라이언트에 발급(수동)


### 참고 
4.2안 버전은 명령어 베이스로 일단 돌려봤는데 잘 먹었음


*  2014  mkdir -p cert/CA cert/server cert/client
*  2015  cd cert
*  2016  openssl genrsa -out CA/ca.key 2048
*  2017  openssl req -x509 -new -nodes -key CA/ca.key -sha256 -days 365   -out CA/ca.crt   -subj "/C=KR/ST=Seoul/L=Seoul/O=MyOrg/OU=CA/CN=MyRootCA"
*  2018  ls
*  2019  openssl genrsa -out server/server.key 2048
*  2020  openssl req -new -key server/server.key -out server/server.csr   -subj "/C=KR/ST=Seoul/L=Seoul/O=MyOrg/OU=Server/CN=localhost"
*  2021  openssl x509 -req -in server/server.csr -CA CA/ca.crt -CAkey CA/ca.key   -CAcreateserial -out server/server.crt -days 365 -sha256
*  2022  openssl genrsa -out client/client.key 2048
*  2023  openssl req -new -key client/client.key -out client/client.csr   -subj "/C=KR/ST=Seoul/L=Seoul/O=MyOrg/OU=Client/CN=myclient"
*  2024  openssl x509 -req -in client/client.csr -CA CA/ca.crt -CAkey CA/ca.key   -CAcreateserial -out client/client.crt -days 365 -sha256
*  2025  openssl verify -CAfile CA/ca.crt client/client.crt
*  2026  openssl verify -CAfile CA/ca.crt server/server.crt
*  2027  history



