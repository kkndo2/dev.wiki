# HTTPS

* <https://opentutorials.org/course/228/4894>
* <https://webactually.com/2018/11/http%EC%97%90%EC%84%9C-https%EB%A1%9C-%EC%A0%84%ED%99%98%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%9C-%EC%99%84%EB%B2%BD-%EA%B0%80%EC%9D%B4%EB%93%9C/>
* <https://jeong-pro.tistory.com/89>
* <https://tech.ssut.me/https-is-faster-than-http/>

## 개념

* HTTPS : HTTP프로토콜에 SSL(TLS) 레이어를 입한 형태
* SSL : 네스케이스 사에서 개발한 프로토콜. 표준화기구인 IETF로 관리가 변경되면서 TLS로 이름이 변경됨. 현재는 보안이슈로 사용되지 않음
* TLS : IETF 표준 프로토콜. 현재 사용되는 중..용어는 SSL로 혼용되어 불리우는 것 같음.
* SSL 에 사용되는 암호화 개념
  * 대칭키 : 암호화/복호화를 하나의 키로 사용.
    * 컴퓨터의  자원이 공개키보다 적게 사용됨.
  * 공개키방식 : 공개키`public key`, 개인키`private key` 로 구성.
    * 공개키로 암호화 => 개인키로 복호화
    * 개인키로 암호화 => 공개키로 복호화
    * 컴퓨터의 자원을 많이 소모하는 방식.
    * 개인키가 있으면 언제든지 공개키 생성가능함.
* 전자서명: 비공개키의 소유자가 암호화된 정보를 공개키와 함께 전송, 정보를 제공받는 쪽에서는 공개키로 정보를 복호화함. 공개키가 노출되는 구조지만, 암호화가 목적이아니라, `정보제공자가 비공개키로 암호화했다는 것을 의미` 하기때문에, 정보제공자의 신원이 보장됨. 
* 인증서
  * CA : 클라이언트가 접속한 서버가 의도한 서버가 맞는지 보장해주는 기업. 엄격하게 공인된 기업만 가능. 세계적으로 공인된 `CA의 공개키는 브라우저가 이미 알고있음`.
  * 사설인증기관 : 개발이나 다른 목적으로 자신이 직접 CA의 역할을 할 수 있음.
  * SSL 인증서의 내용
    * 서비스의 정보 (인증서를 발급한 CA, 서비스 도메인 등..)
    * 서버측 공개키 (`신청하는 업체의 공개키`, 공개키 암호화 방법)
  * 인증서의 공개키 / 도메인 등의 정보는 CA로부터 인증서를 구입할때 제출
  * 루트인증서(`*.crt`) : 구버전의 브라우저도 알고있는 공인된 인증기관(최상위기관)의 인증서
  * 체인인증서(`*.crt`) : `루트인증서` 와 최종적으로 발급받는 `업체의 인증서` 사이에 중간역할을 하는 인증기관의 인증서, 인증서 루트인증기관이 모든 인증서 발급을 할 수 없으니, 상위업체(루트)의 인증을 받은 뒤 실제 사용 업체들에게 인증서를 발급해 주는 듯. 인증서 발급업체별로, 루트인증서와 체인인증서를 묶어서 주기도하고 따로주기도 한다고 함. 
  * 도메인 인증서 : 사용하려고하는 업체가 발급받은 인증서. 정확한 용어는 아닌듯. 검색되는 페이지마다 부르는 용어가 다르다. 어쨋든 애플리케이션 서버 본인의 인증서.
  * 풀체인인증서 : 실제 서비스시에는 루트인증서와 체인인증서, 그리고 도메인인증서를 묶어서 하나의 인증서로 제공을 해야, 구버전이나 모바일 브라우저에서는 중간업체(체인)에 대한 인증서를 보유하고있지않고, 루트인증서만 보유하고있기때문에, 루트~체인~도메인 의 모든 인증서를 하나로 합쳐서 서비스해야, 문제가 없다고 함.
* CSR : 인증업체에 인증서 발급을 신청하기위한 정보가 담긴 파일
* CA 리스트
  * 브라우저들은 공인된 CA리스트와 각 CA의 공개키를 알고있다.
* SSL은 공개키 와 대칭키를 혼합해서 사용함.
  * 클라이언트의 실제 요청내용은  `session key` 를 키값으로 한 대칭키 방식으로 암호화되서 전송된다.
  * 실제 요청처리는 컴퓨터 자원이 적게 소모되는 `대칭키 방식`으로 암호화를 하고,
  * 그 `대칭키 방식의 키를 상대에게 전송할때`는 노출의 위험이 있기 때문에, 컴퓨터 자원이 많이 소모되고 느리지만, 안전한 `공개키 방식`으로 `대칭키의 키를 전달`한다.
* Diffie Hellman key : <https://rsec.kr/?p=242>

## 구조

* 애플리케이션 업체(서버)
  * 업체 `자신의 개인키를 보유`하고있음
  * CA에 공개키와 도메인정보등을 제공하고 인증서를 제공받음
  * CA에서 제공한 `암호화된 인증서를 보유`하고 있음.
    * 인증서 안에 `자신의 공개키`가 포함되어있음
  * 클라이언트로부터 최초 요청이 오게되면 `암호화된 인증서`를 클라이언트에게 제공함
  * 클라이언트로부터 `대칭키로 암호화된 pre master key`가 오면, `자신의 개인키`로 복호화함.
    * 서버와 클라이언트는 최종적으로 `pre master key` => `master key` => `session key`를 생성하게되고, 이 `session key`를 이용해, 대칭키 방식으로 실제 데이터를 주고 받게된다.
* CA
  * CA 자신만의 공개키/개인키를 보유하고있음. CA의 개인키는 엄청중요하며 절대 노출되어선 안됨
  * 업체로부터 공개키를 받아서, 인증서(공개키/공개키의 암호화방법 등이 담김)를 만들고, `CA자신의 개인키로 암호화`해서 `애플리케이션 업체에 제공`함
    * 실제 인증서 발급시에는, 서버의 공개키 없이 신청해도,  `인증서`와 `서버의 개인키`를 발급해주는 것 같음 (서버의 개인키를 인증서 발급업체에서 생성해서 주는 듯..)
* 클라이언트(브라우저)
  * 서버에 index.html 요청함
    * 클라이언트가 사용가능한 암호화 방식드을 같이 전송함.
  * `암호화된 인증서`와 `서버의 랜덤데이터`, `선택된 암호화방식` 을 서버로부터 전달받음.
    * 인증서를 발급한 CA가 브라우저에 내장된 CA 리스트에 있는지 확인
    * 브라우저가 해당 CA의 공개키를 알고있으므로, `암호화된 인증서를 복호화`
    * 여기에서, 해당 CA로부터 인증된 신뢰할 수 있는 사이트라는 것이 증명됨
    * 복호화의 결과로, `서버의 공개키를 얻게됨`
  * 클라이언트는 `클라이언트의 랜덤데이터`와 `서버의 랜덤데이터`를 조합해서 `pre master secret`을 생성
    * 제 3자에게 노출되면 안되는 키
    * 클라이언트는 이 키를 `서버의 공개키`로 암호화해서 서버에 전송.
  * `pre master kye` 공유 후, 서버와 일련의 과정을 거쳐서 `session key`를 서버와 공유하게됨.
  * 서버와 통신할때, `session key`를 사용해서 암호화 후 요청보냄

## 전체 페이지 적용

* 예전처럼, 로그인 / 주문관련페이지에만 https 를 적용하는게 아니라, 모든페이지에 https를 적용하라고함.
  (예전처럼 속도이슈 없다고 함)
* http://www.econovill.com/news/articleView.html?idxno=309031



## 로컬 개발환경에서의 ssl 설정

* <https://letsencrypt.org/docs/certificates-for-localhost/>
* <https://medium.freecodecamp.org/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec>
* <https://www.lesstif.com/pages/viewpage.action?pageId=6979614#>
* <http://blog.hongstalk.com/?p=226>

## ununtu & nginx ON vagrnat, windows 로컬개발환경 ssl설정 샘플

* root CA 용 인증서 생성
  
```bash
# root 계정
su

# 인증서 / 개인키 저장해둘 디렉토리
mkdir /etc/tls
cd /etc/tls

# 루트CA 용 개인키 생성
openssl genrsa -aes256 -out /etc/tls/dev-rootca.key 2048

# 개인키 권한설정
chmod 600 /etc/tls/dev-rootca.key

# CSR 생성을 위한 conf 파일 생성
nano /etc/tls/dev-rootca-openssl.conf

# CSR 생성 (인증서요청)
openssl req -new -key /etc/tls/dev-rootca.key -out /etc/tls/dev-rootca.csr -config /etc/tls/dev-rootca-openssl.conf

# self-signed 인증서 생성
openssl x509 -req \
-days 3650 \
-extensions v3_ca \
-set_serial 1 \
-in /etc/tls/dev-rootca.csr \
-signkey /etc/tls/dev-rootca.key \
-out /etc/tls/dev-rootca.crt \
-extfile dev-rootca-openssl.conf

# 잘 생성되었나 출력
openssl x509 -text -in /etc/tls/dev-rootca.crt

```

* dev-rootca-openssl.conf
  
```conf
[ req ]
default_bits            = 2048
default_md              = sha1
default_keyfile         = lesstif-rootca.key
distinguished_name      = req_distinguished_name
extensions             = v3_ca
req_extensions = v3_ca
  
[ v3_ca ]
basicConstraints       = critical, CA:TRUE, pathlen:0
subjectKeyIdentifier   = hash
##authorityKeyIdentifier = keyid:always, issuer:always
keyUsage               = keyCertSign, cRLSign
nsCertType             = sslCA, emailCA, objCA
[req_distinguished_name ]
countryName                     = Country Name (2 letter code)
countryName_default             = KR
countryName_min                 = 2
countryName_max                 = 2

# 회사명 입력
organizationName              = Organization Name (eg, company)
organizationName_default      = kkndo2 Inc.
  
# 부서 입력
#organizationalUnitName          = Organizational Unit Name (eg, section)
#organizationalUnitName_default  = Condor Project
  
# SSL 서비스할 domain 명 입력
commonName                     = localhost
commonName_default             = Self Signed CA
commonName_max                 = 64 
```

* 도메인(서버) 인증서 생성

```bash
# 루트계정
su

# 도메인의 개인키 생성
openssl genrsa -out /etc/tls/localhost.key 2048

# 권한 수정
chmod 600 /etc/tls/localhost.key

# 인증서 요청 conf 파일 생성
nano /etc/tls/localhost.conf

# CSR 생성
openssl req -new  -key /etc/tls/localhost.key -out /etc/tls/localhost.csr -config localhost.conf

# 인증서 생성
openssl x509 -req -days 1825 -extensions v3_user -in /etc/tls/localhost.csr \
-CA /etc/tls/dev-rootca.crt -CAcreateserial \
-CAkey  /etc/tls/dev-rootca.key \
-out /etc/tls/localhost.crt  -extfile localhost.conf
```

* localhost.conf

```conf
[ req ]
default_bits            = 2048
default_md              = sha1
default_keyfile         = localhost.key
distinguished_name      = req_distinguished_name
extensions             = v3_user
## 인증서 요청시에도 extension 이 들어가면 authorityKeyIdentifier 를 찾지 못해 에러가 나므로 막아둔다.
## req_extensions = v3_user
 
[ v3_user ]
# Extensions to add to a certificate request
basicConstraints = CA:FALSE
authorityKeyIdentifier = keyid,issuer
subjectKeyIdentifier = hash
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
## SSL 용 확장키 필드
extendedKeyUsage = serverAuth,clientAuth
subjectAltName          = @alt_names
[ alt_names]
## Subject AltName의 DNSName field에 SSL Host 의 도메인 이름을 적어준다.
## 멀티 도메인일 경우 *.lesstif.com 처럼 쓸 수 있다.
DNS.1   = localhost
 
[req_distinguished_name ]
countryName                     = Country Name (2 letter code)
countryName_default             = KR
countryName_min                 = 2
countryName_max                 = 2

# 회사명 입력
organizationName              = Organization Name (eg, company)
organizationName_default      = kkndo2 Inc.
  
# 부서 입력
organizationalUnitName          = Organizational Unit Name (eg, section)
organizationalUnitName_default  = 
  
# SSL 서비스할 domain 명 입력
commonName                      = Common Name (eg, your name or your server's hostname)
commonName_default             = localhost
commonName_max                  = 64
```

### nginx - ssl 적용

* <https://www.lesstif.com/pages/viewpage.action?pageId=27984443>
* <https://twpower.github.io/44-set-free-https-by-using-letsencrypt>
  
* 루트 & 도메인인증서 하나로 연결
  
```bash
  cat /etc/tls/localhost.crt /etc/tls/dev-rootca.crt > /etc/tls/chain.crt
```

* dh-param.pem 생성 : 이거 생성안하면 nginx 에서 `nginx -t` 로 검사할때 오류남
  
```bash
openssl dhparam -dsaparam -out /etc/ssl/certs/dhparam.pem 4096
```

* Nginx 설정 `nano /etc/nginx/sites-available/default`

```conf
server{
    ...
    listen 443 ssl;

    server_name [domain] [another_domain];

    ssl_certificate /etc/tls/chain.crt;
    ssl_certificate_key /etc/tls/localhost.key;
    ...
}

server{
    ...
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_stapling on;
    ssl_stapling_verify on;
    add_header Strict-Transport-Security max-age=15768000;
    ...
}

server {
    listen 80;
    server_name localhost;
    return 301 https://$host$request_uri;
}
```

* Nginx 재실행
  
```bash
# nginx 설정 문법확인
nginx -t

# 서비스 재시작
service nginx reload
```

* Vagrantfile 수정 : vagrant에 ssl 포트 연결해줘야함.

```yaml
# 로컬에 ssl 포트를 가상으로 연결
config.vm.network "forwarded_port", guest: 443, host: 443
```

* 여기까지하면 크롬에서 https://localhost 로 접속됨
  * 크롬에서 안전하지 않은 페이지로 https 실행중인 상태
* Windows 에 `self signed 루트인증서`를 안전한 인증서로 등록
  * `cmd` > 관리자 권한으로 실행 > `certutil -addstore -f “ROOT” d:\dev-rootca.crt`
  * 이거까지하면, 크롬에서 안전한 인증서로 표시됨  (빨간경고 없어짐)

## 무료 인증서 발급

* <https://letsencrypt.org/>
* <https://certbot.eff.org/lets-encrypt/ubuntuxenial-nginx>
* <https://happist.com/561215/lets-encrypt-ssl-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EC%84%A4%EC%B9%98-%EB%B0%8F-%ED%99%9C%EC%9A%A9-%ED%8C%81-6%EA%B0%80%EC%A7%80/>
* <https://findstar.pe.kr/2018/09/08/lets-encrypt-certificates-rate-limit/>
* <https://kr.minibrary.com/353/>
* <https://www.kudryavka.me/?p=7>
* 설명잘됨 : <https://blog.inidog.com/p/201901062488>