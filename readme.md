# B3-1 | AWS 웹 서비스 인프라 구축

## 1. 프로젝트 개요

### 1-1. 프로젝트 목적

AWS 클라우드 환경에서 컴퓨팅, 네트워크, 스토리지 및 보안 요소를 조합하여 외부에서 접속 가능한 웹 서비스 인프라를 구축한다.

VPC를 통해 격리된 네트워크를 구성하고, EC2 인스턴스에 Nginx 웹 서버를 설치하여 웹 페이지를 배포한다.

또한 IAM 최소권한 원칙과 Security Group을 적용하고, 인프라 구축 과정에서 발생하는 권한 및 통신 오류의 원인을 분석하여 해결한다.

프로젝트 종료 후에는 생성한 리소스를 정리하고 비용 발생 여부를 확인한다.

### 1-2. 주요 수행 항목

- [x] AWS 계정 및 MFA 설정
- [x] IAM 사용자 생성 및 권한 정책 설정
- [x] VPC 및 Public Subnet 구성
- [x] Internet Gateway 생성 및 연결
- [x] Route Table 설정
- [x] Security Group 설정
- [x] EC2 인스턴스 생성
- [x] SSH 원격 접속
- [x] EC2 외부 인터넷 통신 검증
- [x] Nginx 웹 서버 설치 및 실행
- [x] 웹 페이지 제작 및 배포
- [x] 외부 HTTP 접속 검증
- [x] 트러블슈팅 및 보안 설정 문서화
- [x] AWS 리소스 정리 및 비용 확인

---

## 2. 개발 및 구축 환경

| 구분 | 사용 환경 |
|---|---|
| 클라우드 플랫폼 | Amazon Web Services (AWS) |
| AWS 계정 플랜 | Free Plan |
| 리전 | Asia Pacific (Seoul) |
| 리전 코드 | ap-northeast-2 |
| 가용 영역 | ap-northeast-2a |
| 로컬 운영체제 | Windows |
| 개발 도구 | Visual Studio Code |
| 터미널 | PowerShell |
| 버전 관리 | Git / GitHub |
| 서버 운영체제 | Ubuntu Server 24.04 LTS |
| 웹 서버 | Nginx 1.24.0 |
| 웹 페이지 | HTML / CSS |
| 원격 접속 | SSH |
| 파일 전송 | SCP |

---

## 3. 인프라 아키텍처

### 3-1. 전체 구성도

![AWS 인프라 아키텍처](docs/architecture.png)

### 3-2. AWS 리소스 구성

| 리소스 | 이름 | 주요 설정 |
|---|---|---|
| IAM User | B3-1-Sinai | MFA 적용 |
| IAM Policy | B3-1-Custom-Policy | EC2 및 VPC 관련 권한 |
| VPC | B3-1-VPC | 10.0.0.0/16 |
| Public Subnet | B3-1-Public-Subnet | 10.0.1.0/24 |
| Internet Gateway | B3-1-IGW | B3-1-VPC에 연결 |
| Route Table | B3-1-Public-RT | Public Subnet에 연결 |
| Security Group | B3-1-Web-SG | HTTP 80 / SSH 22 |
| EC2 | B3-1-Web-EC2 | t3.micro |
| EBS | Root Volume | gp3 / 8 GiB |
| Key Pair | B3-1-KeyPair | RSA / PEM |

### 3-3. 주요 구성 요소의 역할

| 구성 요소 | 역할 |
|---|---|
| IAM | AWS 리소스에 대한 사용자 및 작업 권한 관리 |
| VPC | 논리적으로 격리된 가상 네트워크 |
| Subnet | VPC 내부의 IP 주소 영역 분리 |
| Internet Gateway | VPC와 외부 인터넷 간 통신 지원 |
| Route Table | 목적지 IP에 따른 데이터 전달 경로 결정 |
| Security Group | EC2 인스턴스의 네트워크 접근 제어 |
| EC2 | 운영체제 및 웹 서버가 실행되는 가상 서버 |
| EBS | EC2의 운영체제 및 파일을 저장하는 블록 스토리지 |
| Nginx | HTTP 요청을 처리하고 웹 페이지를 제공하는 웹 서버 |
# B3-1 | AWS 웹 서비스 인프라 구축

## 1. 프로젝트 개요

### 1-1. 프로젝트 목적

AWS 클라우드 환경에서 컴퓨팅, 네트워크, 스토리지 및 보안 요소를 조합하여 외부에서 접속 가능한 웹 서비스 인프라를 구축한다.

VPC를 통해 격리된 네트워크를 구성하고, EC2 인스턴스에 Nginx 웹 서버를 설치하여 웹 페이지를 배포한다.

또한 IAM 최소권한 원칙과 Security Group을 적용하고, 인프라 구축 과정에서 발생하는 권한 및 통신 오류의 원인을 분석하여 해결한다.

프로젝트 종료 후에는 생성한 리소스를 정리하고 비용 발생 여부를 확인한다.

### 1-2. 주요 수행 항목

- [x] AWS 계정 및 MFA 설정
- [x] IAM 사용자 생성 및 권한 정책 설정
- [x] VPC 및 Public Subnet 구성
- [x] Internet Gateway 생성 및 연결
- [x] Route Table 설정
- [x] Security Group 설정
- [x] EC2 인스턴스 생성
- [x] SSH 원격 접속
- [x] EC2 외부 인터넷 통신 검증
- [x] Nginx 웹 서버 설치 및 실행
- [x] 웹 페이지 제작 및 배포
- [x] 외부 HTTP 접속 검증
- [x] 트러블슈팅 및 보안 설정 문서화
- [x] AWS 리소스 정리 및 비용 확인

---

## 2. 개발 및 구축 환경

| 구분 | 사용 환경 |
|---|---|
| 클라우드 플랫폼 | Amazon Web Services (AWS) |
| AWS 계정 플랜 | Free Plan |
| 리전 | Asia Pacific (Seoul) |
| 리전 코드 | ap-northeast-2 |
| 가용 영역 | ap-northeast-2a |
| 로컬 운영체제 | Windows |
| 개발 도구 | Visual Studio Code |
| 터미널 | PowerShell |
| 버전 관리 | Git / GitHub |
| 서버 운영체제 | Ubuntu Server 24.04 LTS |
| 웹 서버 | Nginx 1.24.0 |
| 웹 페이지 | HTML / CSS |
| 원격 접속 | SSH |
| 파일 전송 | SCP |

---

## 3. 인프라 아키텍처

### 3-1. 전체 구성도

![AWS 인프라 아키텍처](docs/architecture.png)

### 3-2. AWS 리소스 구성

| 리소스 | 이름 | 주요 설정 |
|---|---|---|
| IAM User | B3-1-Sinai | MFA 적용 |
| IAM Policy | B3-1-Custom-Policy | EC2 및 VPC 관련 권한 |
| VPC | B3-1-VPC | 10.0.0.0/16 |
| Public Subnet | B3-1-Public-Subnet | 10.0.1.0/24 |
| Internet Gateway | B3-1-IGW | B3-1-VPC에 연결 |
| Route Table | B3-1-Public-RT | Public Subnet에 연결 |
| Security Group | B3-1-Web-SG | HTTP 80 / SSH 22 |
| EC2 | B3-1-Web-EC2 | t3.micro |
| EBS | Root Volume | gp3 / 8 GiB |
| Key Pair | B3-1-KeyPair | RSA / PEM |

### 3-3. 주요 구성 요소의 역할

| 구성 요소 | 역할 |
|---|---|
| IAM | AWS 리소스에 대한 사용자 및 작업 권한 관리 |
| VPC | 논리적으로 격리된 가상 네트워크 |
| Subnet | VPC 내부의 IP 주소 영역 분리 |
| Internet Gateway | VPC와 외부 인터넷 간 통신 지원 |
| Route Table | 목적지 IP에 따른 데이터 전달 경로 결정 |
| Security Group | EC2 인스턴스의 네트워크 접근 제어 |
| EC2 | 운영체제 및 웹 서버가 실행되는 가상 서버 |
| EBS | EC2의 운영체제 및 파일을 저장하는 블록 스토리지 |
| Nginx | HTTP 요청을 처리하고 웹 페이지를 제공하는 웹 서버 |

### 3-4. AWS VPC Resource Map

![VPC Resource Map](images/19_01_vpc_resource_map_1.png)
![VPC Resource Map](images/19_01_vpc_resource_map_2.png)

---

## 4. IAM 및 보안 설정

### 4-1. IAM 사용자 및 권한 정책

Root 계정의 직접적인 인프라 운영을 최소화하기 위해 별도의 IAM 사용자를 생성하였다.

| 항목 | 설정 내용 |
|---|---|
| IAM 사용자 | B3-1-Sinai |
| 사용자 정의 정책 | B3-1-Custom-Policy |
| 허용 리전 | ap-northeast-2 |
| Root MFA | 활성화 |
| IAM 사용자 MFA | 활성화 |
| IAM Access Key | 생성하지 않음 |
| AdministratorAccess | 부여하지 않음 |
| EC2 Instance Profile | 사용하지 않음 |

EC2 및 VPC 인프라 구축에 필요한 작업 권한을 중심으로 정책을 구성하였다.

AWS 콘솔에서 발생하는 리소스 조회 오류를 해결하기 위해 EC2 조회 권한에 `ec2:Describe*` 및 `ec2:GetSecurityGroupsForVpc`를 허용하였다.

리전과 작업 종류를 제한하였으나, 리소스 범위는 `Resource: "*"`를 사용하였으므로 개별 리소스 단위까지 제한한 엄격한 최소권한 정책은 아니다.

### 4-2. Security Group 설정

**인바운드 규칙**

| 유형 | 프로토콜 | 포트 | 허용 대상 |
|---|---|---:|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| SSH | TCP | 22 | 관리자 공인 IPv4 주소/32 |

HTTP는 외부 사용자가 웹 페이지에 접속할 수 있도록 전체 IPv4 주소에 허용하였다.

SSH는 관리자만 원격 접속할 수 있도록 작업 환경의 공인 IP 주소로 제한하였다.

**아웃바운드 규칙**

| 유형 | 프로토콜 | 포트 | 허용 대상 |
|---|---|---|---|
| All Traffic | All | All | 0.0.0.0/0 |

패키지 설치 및 외부 인터넷 통신을 위해 기본 아웃바운드 허용 규칙을 유지하였다.

![Security Group 인바운드 규칙](images/12_02_security_group_inbound_01.png)
![Security Group 인바운드 규칙](images/12_02_security_group_inbound_02.png)

![Security Group 아웃바운드 규칙](images/12_03_security_group_outbound.png)

### 4-3. SSH 인증 및 개인 키 관리

- RSA 방식의 Key Pair 생성
- PEM 형식의 개인 키 사용
- 개인 키를 Git Repository 외부에 저장
- Windows 파일 접근 권한 설정
- SSH 최초 접속 시 서버 Host Key Fingerprint 확인
- 프로젝트 종료 후 AWS Key Pair 및 로컬 개인 키 삭제

### 4-4. 보안 설정의 범위 및 개선 사항

본 프로젝트에서는 기본적인 웹 서비스 인프라 구축 및 접근 제어에 중점을 두었다.

HTTPS 적용, EBS 암호화, 아웃바운드 세부 제한 및 IAM 개별 리소스 단위 권한 제한은 추가 개선 사항으로 남겨 두었다.

자세한 보안 설정 및 검증 내용은 아래 문서를 참고한다.

[보안 설정 및 IAM 권한 관리 문서](docs/security.md)

---

## 5. 네트워크 인프라 구축

### 5-1. VPC 생성

| 항목 | 설정값 |
|---|---|
| 이름 | B3-1-VPC |
| IPv4 CIDR | 10.0.0.0/16 |
| IPv6 | 사용하지 않음 |
| Tenancy | Default |

기존 Default VPC와 분리된 프로젝트 전용 VPC를 생성하였다.
![vpc 생성](images/08_02_vpc_created_1.png)
![vpc 생성](images/08_02_vpc_created_2.png)

### 5-2. Public Subnet 생성

| 항목 | 설정값 |
|---|---|
| 이름 | B3-1-Public-Subnet |
| 소속 VPC | B3-1-VPC |
| IPv4 CIDR | 10.0.1.0/24 |
| 가용 영역 | ap-northeast-2a |
| 전체 IPv4 주소 | 256개 |
| 사용 가능한 IPv4 주소 | 251개 |

AWS에서 예약하는 5개의 IP 주소를 제외하면 251개의 IP 주소를 리소스에 할당할 수 있다.
![subnet 생성](images/09_01_subnet_created.png)


### 5-3. Internet Gateway 생성 및 연결

`B3-1-IGW`를 생성한 후 `B3-1-VPC`에 연결하였다.

![Internet Gateway 연결](images/10_02_igw_attached.png)

### 5-4. Route Table 설정

`B3-1-Public-RT`를 생성하고 Public Subnet에 명시적으로 연결하였다.

| 목적지(Destination) | 대상(Target) | 용도 |
|---|---|---|
| 10.0.0.0/16 | local | VPC 내부 통신 |
| 0.0.0.0/0 | B3-1-IGW | 외부 인터넷 방향 통신 |

![Route Table 설정](images/11_02_route_table_configured.png)

![Route Table과 Subnet 연결](images/11_03_route_table_subnet_associated_01.png)
![Route Table과 Subnet 연결](images/11_03_route_table_subnet_associated_02.png)

#### 최장 접두사 일치(Longest Prefix Match)

Route Table은 목적지 IP 주소와 일치하는 경로가 여러 개일 경우, 접두사 길이가 가장 긴 경로를 우선 선택한다.

예를 들어 목적지 IP가 `10.0.1.18`이라면 `10.0.0.0/16`과 `0.0.0.0/0`에 모두 해당하지만, 접두사가 더 긴 `/16`이 우선하므로 `local` 경로가 선택된다.

| 목적지 IP 예시 | 선택되는 경로 | 전달 대상 |
|---|---|---|
| 10.0.1.18 | 10.0.0.0/16 | local |
| 10.0.2.10 | 10.0.0.0/16 | local |
| 8.8.8.8 | 0.0.0.0/0 | Internet Gateway |

이를 통해 VPC 내부 통신과 외부 인터넷 방향의 통신을 구분할 수 있다.

위 표는 라우팅 원리를 설명하기 위한 예시이며, 해당 IP 주소별 통신을 모두 실험한 결과는 아니다.

### 5-5. Public Subnet의 인터넷 통신 조건

Public Subnet이라는 이름만으로 외부 인터넷 통신이 가능한 것은 아니다.

본 프로젝트에서는 다음 조건을 충족하도록 구성하였다.

- VPC에 Internet Gateway 연결
- Subnet의 Route Table에 Internet Gateway 방향 기본 경로 설정
- EC2 인스턴스에 공인 IPv4 주소 할당
- Security Group을 통한 필요한 트래픽 허용

---

## 6. EC2 인스턴스 구축

### 6-1. 인스턴스 설정

| 항목 | 설정값 |
|---|---|
| 인스턴스 이름 | B3-1-Web-EC2 |
| AMI | Ubuntu Server 24.04 LTS |
| 아키텍처 | x86_64 |
| 인스턴스 유형 | t3.micro |
| vCPU | 2개 |
| 메모리 | 1 GiB |
| Private IPv4 | 10.0.1.18 |
| Public IPv4 | 3.38.107.210 |
| Security Group | B3-1-Web-SG |
| Key Pair | B3-1-KeyPair |
| CPU Credit 설정 | Standard |
| EBS 유형 | gp3 |
| EBS 용량 | 8 GiB |
| Delete on termination | Yes |

※ 위 IP 주소는 프로젝트 수행 당시 할당된 주소이며, 인스턴스 종료 후에는 해당 프로젝트의 접속 주소로 사용할 수 없다.

![EC2 생성 완료](images/14_08_ec2_launch_success_1.png)
![EC2 생성 완료](images/14_08_ec2_launch_success_2.png)

### 6-2. 인스턴스 상태 확인

EC2 인스턴스 생성 후 시스템 상태 검사, 인스턴스 상태 검사 및 연결된 EBS 상태 검사를 확인하였다.

![EC2 상태 검사](images/14_09_ec2_status_check.png)

### 6-3. SSH 원격 접속

Windows PowerShell에서 SSH 명령어를 실행하여 Ubuntu 서버에 접속하였다.

```powershell
ssh -i "$HOME\.ssh\B3-1-KeyPair.pem" ubuntu@3.38.107.210
```

| 명령어 구성 | 의미 |
|---|---|
| ssh | 원격 서버 접속 |
| -i | 인증에 사용할 개인 키 파일 지정 |
| ubuntu | 원격 서버 사용자 계정 |
| 3.38.107.210 | 프로젝트 수행 당시 EC2 공인 IP |

![SSH 접속 성공](images/15_03_02_ssh_connection_success.png)

### 6-4. 외부 인터넷 통신 검증

EC2 내부에서 다음 명령어를 실행하였다.

```bash
curl https://example.com
```

외부 웹 서버로부터 HTML 응답을 수신하여 EC2의 외부 인터넷 통신이 정상적으로 수행됨을 확인하였다.

![EC2 외부 인터넷 통신 검증](images/16_01_ec2_internet_access.png)

---

## 7. Nginx 웹 서버 구축

### 7-1. Nginx 설치

Ubuntu 서버에서 패키지 목록을 갱신하고 Nginx를 설치하였다.

```bash
sudo apt update
sudo apt install -y nginx
```

### 7-2. 웹 서버 실행 상태 확인

```bash
nginx -v
systemctl status nginx --no-pager
```

Nginx가 정상적으로 실행되고 있음을 확인하였다.

![Nginx 서비스 실행 상태](images/17_01_nginx_service_status.png)

### 7-3. 포트 및 프로세스 확인

다음 명령어를 실행하여 웹 서버의 포트 및 프로세스 상태를 확인하였다.

```bash
sudo ss -ltnp
```

- `-l`: LISTEN 상태의 소켓 표시
- `-t`: TCP 통신 표시
- `-n`: IP 주소와 포트 번호를 숫자로 표시
- `-p`: 해당 소켓을 사용하는 프로세스 표시

Nginx가 TCP 80번 포트에서 LISTEN 상태임을 확인하였다.

해당 명령어의 실행 결과는 별도의 이미지로 저장하지 않았다. 웹 서버의 정상 작동 여부는 Nginx 서비스 실행 상태, HTTP 200 OK 응답 및 외부 브라우저 접속 결과를 통해 추가로 검증하였다.

### 7-4. 서버 내부 HTTP 통신 검증

```bash
curl -I http://localhost
```

**실행 결과**

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

서버 내부에서 HTTP 요청을 정상적으로 처리하는 것을 확인하였다.

![Nginx HTTP 200 응답](images/17_03_nginx_http_200.png)

### 7-5. 외부 HTTP 접속 검증

로컬 컴퓨터의 웹 브라우저에서 EC2 공인 IP를 이용하여 Nginx 기본 페이지에 접속하였다.

![Nginx 외부 접속 성공](images/17_04_nginx_external_access.png)

---

## 8. 웹 페이지 제작 및 배포

### 8-1. 웹 페이지 제작

HTML과 CSS를 이용하여 영화 포스터를 표시하는 간단한 웹 페이지를 제작하였다.

| 파일 | 역할 |
|---|---|
| web/index.html | 웹 페이지 구조 및 디자인 |
| web/poster.jpg | 웹 페이지에 표시되는 영화 포스터 |

### 8-2. SCP를 이용한 파일 전송

Windows PowerShell에서 SCP 명령어를 사용하여 웹 페이지 파일을 EC2 인스턴스로 전송하였다.

```powershell
scp -i "$HOME\.ssh\B3-1-KeyPair.pem" .\web\index.html .\web\poster.jpg ubuntu@3.38.107.210:/home/ubuntu/
```

![SCP 파일 전송](images/18_01_scp_file_transfer.png)

### 8-3. Nginx 웹 서비스 디렉터리에 배포

전송된 파일을 Nginx의 기본 웹 서비스 디렉터리로 복사하였다.

```bash
sudo cp /home/ubuntu/index.html /home/ubuntu/poster.jpg /var/www/html/
```

파일이 정상적으로 복사되었는지 확인하였다.

```bash
ls -lh /var/www/html/
```

![웹 서비스 파일 배포](images/18_02_web_files_deployed.png)

### 8-4. 배포 파일 검증

HTML 파일과 이미지 파일의 HTTP 응답을 확인하였다.

```bash
curl -i http://localhost
curl -I http://localhost/poster.jpg
```

![HTML 파일 응답 확인](images/18_03_web_html_verified.png)

![이미지 파일 응답 확인](images/18_04_web_image_verified.png)

---

## 9. 최종 웹 서비스 외부 접속 검증

### 9-1. 검증 방법

과제에서 요구하는 외부 접속 검증 방법 중 웹 브라우저를 통한 HTTP 접속 방식을 선택하였다.

| 항목 | 검증 내용 |
|---|---|
| 접속 방식 | 외부 웹 브라우저 |
| 프로토콜 | HTTP |
| 서비스 포트 | TCP 80 |
| 접속 주소 | http://3.38.107.210 |
| 검증 결과 | 정상 접속 성공 |
| 현재 서비스 상태 | EC2 종료로 서비스 종료 |

### 9-2. 최종 웹 서비스 실행 화면

![최종 웹 서비스 외부 접속 성공](images/18_05_final_web_service.png)

외부 웹 브라우저에서 제작한 웹 페이지의 제목, 영화 포스터, 배경 디자인 및 하단 문구가 정상적으로 표시되는 것을 확인하였다.

### 9-3. 외부 요청 처리 흐름

1. 외부 사용자가 웹 브라우저에 EC2 공인 IP를 입력한다.
2. HTTP 요청이 AWS Internet Gateway를 통해 VPC로 전달된다.
3. Internet Gateway의 공인 IPv4와 사설 IPv4 간 주소 변환을 통해 EC2로 전달된다.
4. Security Group의 인바운드 규칙에 따라 TCP 80번 포트 접근이 허용된다.
5. EC2에서 실행 중인 Nginx가 HTTP 요청을 처리한다.
6. Nginx가 웹 페이지 및 이미지 파일을 응답한다.
7. Public Subnet의 Route Table과 Internet Gateway를 통해 응답이 외부 사용자에게 전달된다.
8. 사용자의 웹 브라우저에 웹 페이지가 표시된다.

Security Group은 상태 저장(Stateful) 방식이므로 허용된 요청에 대한 응답 트래픽은 별도의 반대 방향 허용 규칙 없이 반환될 수 있다.

---

## 10. 트러블슈팅

인프라 구축 과정에서 발생한 권한 및 SSH 접속 오류를 분석하고 해결하였다.

| 구분 | 발생 문제 | 원인 또는 원인 후보 | 해결 방법 | 결과 |
|---|---|---|---|---|
| Case 01 | VPC 생성 후 리소스 조회 오류 | IAM 조회 권한 부족 | EC2 Describe 권한 보완 | 해결 |
| Case 02 | EC2 생성 중 Security Group 조회 오류 | GetSecurityGroupsForVpc 권한 누락 | 해당 IAM 권한 추가 | 해결 |
| Case 03 | SSH 최초 접속 중 Connection aborted | 일시적 통신 중단 등 추정 | 동일한 SSH 명령어로 재접속 | 해결 |

SSH 접속 오류의 정확한 원인은 확정하지 못하였으나, 별도의 네트워크 및 권한 설정 변경 없이 재접속에 성공하였다.

각 사례에 대한 증상, 원인 가설, 확인 과정, 조치, 결과 및 재발 방지 방안은 별도의 문서로 작성하였다.

[트러블슈팅 상세 문서](docs/troubleshooting.md)

---

## 11. 리소스 정리 및 비용 확인

### 11-1. 리소스 삭제 순서

웹 서비스 외부 접속 검증 및 증빙 자료 확보 후 리소스 간 의존 관계를 고려하여 삭제하였다.

```text
EC2 인스턴스 종료
    ↓
EBS 볼륨 삭제 확인
    ↓
Security Group 삭제
    ↓
Route Table 연결 해제 및 삭제
    ↓
Subnet 삭제
    ↓
Internet Gateway 연결 해제 및 삭제
    ↓
VPC 삭제
    ↓
AWS Key Pair 삭제
    ↓
로컬 SSH 개인 키 삭제
    ↓
잔여 리소스 및 비용 확인
```

### 11-2. 최종 잔여 리소스 확인

| 리소스 | 최종 상태 |
|---|---|
| 실행 중인 EC2 | 0개 |
| EBS 볼륨 | 0개 |
| EBS 스냅샷 | 0개 |
| Elastic IP | 0개 |
| Key Pair | 0개 |
| NAT Gateway | 0개 |
| Load Balancer | 0개 |
| Auto Scaling 그룹 | 0개 |
| RDS 데이터베이스 | 0개 |
| 프로젝트 VPC | 삭제 완료 |
| 프로젝트 Subnet | 삭제 완료 |
| 프로젝트 Route Table | 삭제 완료 |
| 프로젝트 Internet Gateway | 삭제 완료 |
| 프로젝트 Security Group | 삭제 완료 |
| 기존 Default VPC | 유지 |
| IAM 사용자 및 정책 | 유지 |

![EC2 잔여 리소스 최종 확인](images/20_11_01_root_ec2_remaining_resources.png)

![VPC 잔여 리소스 확인](images/20_09_02_vpc_remaining_resources_1.png)

![VPC 잔여 리소스 확인](images/20_09_02_vpc_remaining_resources_2.png)

### 11-3. 비용 및 크레딧 확인

| 항목 | 확인 결과 |
|---|---|
| 확인 일자 | 2026년 12월 28일 |
| 12월 예상 청구 금액 | USD 0.00 |
| 총 사용 가능 크레딧 | USD 120.00 |
| EC2 대시보드 잔여 크레딧 | USD 119.999936 |
| 무료 플랜 잔여 기간 | 176일 |
| 무료 플랜 종료 예정일 | 2027년 6월 22일 |

![AWS 예상 청구 금액](images/20_10_01_billing_summary.png)

![AWS 무료 크레딧 확인](images/20_10_03_credit_balance.png)

비용 및 크레딧 정보는 반영이 지연될 수 있으므로 확인 시점의 예상 청구 금액을 기준으로 기록하였다.

서비스 사용 비용이 전혀 발생하지 않았거나 최종 청구 금액이 확정되었다는 의미는 아니다.

잔여 리소스 점검 범위는 서울 리전의 프로젝트 관련 리소스이다.

[리소스 정리 체크리스트 및 비용 확인 문서](docs/cleanup-checklist.md)

---

## 12. Repository 구성

```text
repository/
├── README.md
├── docs/
│   ├── architecture.png
│   ├── security.md
│   ├── troubleshooting.md
│   └── cleanup-checklist.md
├── images/
│   └── AWS 구축 및 검증 증빙 이미지
└── web/
    ├── index.html
    └── poster.jpg
```

---

## 13. 프로젝트 결과물

| 결과물 | 내용 | 파일 |
|---|---|---|
| 아키텍처 구성도 | AWS 리소스 구성 및 통신 흐름 | [architecture.png](docs/architecture.png) |
| 외부 접속 증빙 | 최종 웹 페이지 접속 성공 화면 | [외부 접속 증빙](images/18_05_final_web_service.png) |
| 보안 설정 문서 | IAM, MFA, Security Group 및 SSH 보안 | [security.md](docs/security.md) |
| 트러블슈팅 문서 | 권한 및 SSH 접속 오류 분석 | [troubleshooting.md](docs/troubleshooting.md) |
| 리소스 정리 문서 | 삭제 과정, 잔여 리소스 및 비용 확인 | [cleanup-checklist.md](docs/cleanup-checklist.md) |
| 웹 페이지 소스 | HTML 및 CSS | [index.html](web/index.html) |

---

## 14. 프로젝트를 통해 학습한 내용

### 14-1. 클라우드 인프라

- AWS에서 가상 네트워크와 가상 서버를 생성하는 방법
- VPC, Subnet, Internet Gateway 및 Route Table의 역할과 관계
- EC2와 EBS의 역할 및 리소스 생명주기
- 공인 IP와 사설 IP의 차이
- CIDR 및 최장 접두사 일치 원리

### 14-2. 보안 및 접근 제어

- Root 계정과 IAM 사용자의 역할 차이
- IAM 최소권한 원칙 및 정책 구성
- MFA를 통한 계정 보안 강화
- Security Group을 이용한 포트 및 접근 IP 제한
- SSH 공개 키 기반 인증 및 개인 키 관리

### 14-3. 웹 서비스 구축 및 운영

- SSH를 이용한 원격 서버 관리
- SCP를 이용한 파일 전송
- Ubuntu 환경에서 Nginx 설치 및 실행
- HTTP 요청 및 응답 구조
- 프로세스와 LISTEN 포트의 관계
- 서버 내부 통신과 외부 접속 검증의 차이

### 14-4. 문제 해결 및 비용 관리

- 오류 메시지를 기반으로 IAM 권한 문제 분석
- 문제의 원인 가설 수립 및 검증
- AWS 리소스 간 의존 관계에 따른 삭제 순서
- 잔여 리소스 확인을 통한 추가 비용 발생 방지
- AWS 서비스 사용 비용과 크레딧 및 실제 청구 금액의 차이

---

## 15. 향후 개선 방향

- 도메인 및 HTTPS 적용
- IAM 개별 리소스 단위 권한 제한
- EBS 볼륨 암호화 적용
- Security Group 아웃바운드 규칙 세분화
- 웹 서버 로그 분석 및 모니터링 자동화
- 인프라 구축 및 배포 과정 자동화
- AWS 비용 모니터링 및 예산 알림 설정

---

## 16. 최종 결과

AWS 서울 리전에서 VPC 기반의 웹 서비스 인프라를 직접 구축하고, EC2 인스턴스에 Nginx 웹 서버를 설치하여 외부에서 접속 가능한 웹 페이지를 배포하였다.

IAM 권한 정책과 Security Group을 적용하여 AWS 리소스 관리 권한 및 네트워크 접근을 제어하였으며, 구축 과정에서 발생한 오류를 분석하고 해결하였다.

웹 서비스의 정상 동작을 검증한 후 프로젝트에서 생성한 인프라 리소스를 정리하고 잔여 리소스 및 예상 청구 금액을 확인하였다.

이를 통해 클라우드 인프라의 구성, 네트워크 통신, 접근 제어, 웹 서비스 배포, 문제 해결 및 리소스 관리의 전체 과정을 학습하였다.

**프로젝트 수행 완료**

※ 현재 EC2 인스턴스 및 프로젝트 네트워크는 삭제된 상태이며, 웹 서비스의 정상 동작 여부는 프로젝트 수행 당시 확보한 증빙 자료를 통해 확인할 수 있다.
### 3-4. AWS VPC Resource Map

![VPC Resource Map](images/19_01_vpc_resource_map_1.png)
![VPC Resource Map](images/19_01_vpc_resource_map_2.png)

---

## 4. IAM 및 보안 설정

### 4-1. IAM 사용자 및 권한 정책

Root 계정의 직접적인 인프라 운영을 최소화하기 위해 별도의 IAM 사용자를 생성하였다.

| 항목 | 설정 내용 |
|---|---|
| IAM 사용자 | B3-1-Sinai |
| 사용자 정의 정책 | B3-1-Custom-Policy |
| 허용 리전 | ap-northeast-2 |
| Root MFA | 활성화 |
| IAM 사용자 MFA | 활성화 |
| IAM Access Key | 생성하지 않음 |
| AdministratorAccess | 부여하지 않음 |
| EC2 Instance Profile | 사용하지 않음 |

EC2 및 VPC 인프라 구축에 필요한 작업 권한을 중심으로 정책을 구성하였다.

AWS 콘솔에서 발생하는 리소스 조회 오류를 해결하기 위해 EC2 조회 권한에 `ec2:Describe*` 및 `ec2:GetSecurityGroupsForVpc`를 허용하였다.

리전과 작업 종류를 제한하였으나, 리소스 범위는 `Resource: "*"`를 사용하였으므로 개별 리소스 단위까지 제한한 엄격한 최소권한 정책은 아니다.

### 4-2. Security Group 설정

**인바운드 규칙**

| 유형 | 프로토콜 | 포트 | 허용 대상 |
|---|---|---:|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| SSH | TCP | 22 | 관리자 공인 IPv4 주소/32 |

HTTP는 외부 사용자가 웹 페이지에 접속할 수 있도록 전체 IPv4 주소에 허용하였다.

SSH는 관리자만 원격 접속할 수 있도록 작업 환경의 공인 IP 주소로 제한하였다.

**아웃바운드 규칙**

| 유형 | 프로토콜 | 포트 | 허용 대상 |
|---|---|---|---|
| All Traffic | All | All | 0.0.0.0/0 |

패키지 설치 및 외부 인터넷 통신을 위해 기본 아웃바운드 허용 규칙을 유지하였다.

![Security Group 인바운드 규칙](images/12_02_security_group_inbound_01.png)
![Security Group 인바운드 규칙](images/12_02_security_group_inbound_02.png)

![Security Group 아웃바운드 규칙](images/12_03_security_group_outbound.png)

### 4-3. SSH 인증 및 개인 키 관리

- RSA 방식의 Key Pair 생성
- PEM 형식의 개인 키 사용
- 개인 키를 Git Repository 외부에 저장
- Windows 파일 접근 권한 설정
- SSH 최초 접속 시 서버 Host Key Fingerprint 확인
- 프로젝트 종료 후 AWS Key Pair 및 로컬 개인 키 삭제

### 4-4. 보안 설정의 범위 및 개선 사항

본 프로젝트에서는 기본적인 웹 서비스 인프라 구축 및 접근 제어에 중점을 두었다.

HTTPS 적용, EBS 암호화, 아웃바운드 세부 제한 및 IAM 개별 리소스 단위 권한 제한은 추가 개선 사항으로 남겨 두었다.

자세한 보안 설정 및 검증 내용은 아래 문서를 참고한다.

[보안 설정 및 IAM 권한 관리 문서](docs/security.md)

---

## 5. 네트워크 인프라 구축

### 5-1. VPC 생성

| 항목 | 설정값 |
|---|---|
| 이름 | B3-1-VPC |
| IPv4 CIDR | 10.0.0.0/16 |
| IPv6 | 사용하지 않음 |
| Tenancy | Default |

기존 Default VPC와 분리된 프로젝트 전용 VPC를 생성하였다.

### 5-2. Public Subnet 생성

| 항목 | 설정값 |
|---|---|
| 이름 | B3-1-Public-Subnet |
| 소속 VPC | B3-1-VPC |
| IPv4 CIDR | 10.0.1.0/24 |
| 가용 영역 | ap-northeast-2a |
| 전체 IPv4 주소 | 256개 |
| 사용 가능한 IPv4 주소 | 251개 |

AWS에서 예약하는 5개의 IP 주소를 제외하면 251개의 IP 주소를 리소스에 할당할 수 있다.

### 5-3. Internet Gateway 생성 및 연결

`B3-1-IGW`를 생성한 후 `B3-1-VPC`에 연결하였다.

![Internet Gateway 연결](images/10_02_igw_attached_01.png)
![Internet Gateway 연결](images/10_02_igw_attached_02.png)

### 5-4. Route Table 설정

`B3-1-Public-RT`를 생성하고 Public Subnet에 명시적으로 연결하였다.

| 목적지(Destination) | 대상(Target) | 용도 |
|---|---|---|
| 10.0.0.0/16 | local | VPC 내부 통신 |
| 0.0.0.0/0 | B3-1-IGW | 외부 인터넷 방향 통신 |

![Route Table 설정](images/11_02_route_table_configured.png)

![Route Table과 Subnet 연결](images/11_03_route_table_subnet_associated_01.png)
![Route Table과 Subnet 연결](images/11_03_route_table_subnet_associated_02.png)

#### 최장 접두사 일치(Longest Prefix Match)

Route Table은 목적지 IP 주소와 일치하는 경로가 여러 개일 경우, 접두사 길이가 가장 긴 경로를 우선 선택한다.

예를 들어 목적지 IP가 `10.0.1.18`이라면 `10.0.0.0/16`과 `0.0.0.0/0`에 모두 해당하지만, 접두사가 더 긴 `/16`이 우선하므로 `local` 경로가 선택된다.

| 목적지 IP 예시 | 선택되는 경로 | 전달 대상 |
|---|---|---|
| 10.0.1.18 | 10.0.0.0/16 | local |
| 10.0.2.10 | 10.0.0.0/16 | local |
| 8.8.8.8 | 0.0.0.0/0 | Internet Gateway |

이를 통해 VPC 내부 통신과 외부 인터넷 방향의 통신을 구분할 수 있다.

위 표는 라우팅 원리를 설명하기 위한 예시이며, 해당 IP 주소별 통신을 모두 실험한 결과는 아니다.

### 5-5. Public Subnet의 인터넷 통신 조건

Public Subnet이라는 이름만으로 외부 인터넷 통신이 가능한 것은 아니다.

본 프로젝트에서는 다음 조건을 충족하도록 구성하였다.

- VPC에 Internet Gateway 연결
- Subnet의 Route Table에 Internet Gateway 방향 기본 경로 설정
- EC2 인스턴스에 공인 IPv4 주소 할당
- Security Group을 통한 필요한 트래픽 허용

---

## 6. EC2 인스턴스 구축

### 6-1. 인스턴스 설정

| 항목 | 설정값 |
|---|---|
| 인스턴스 이름 | B3-1-Web-EC2 |
| AMI | Ubuntu Server 24.04 LTS |
| 아키텍처 | x86_64 |
| 인스턴스 유형 | t3.micro |
| vCPU | 2개 |
| 메모리 | 1 GiB |
| Private IPv4 | 10.0.1.18 |
| Public IPv4 | 3.38.107.210 |
| Security Group | B3-1-Web-SG |
| Key Pair | B3-1-KeyPair |
| CPU Credit 설정 | Standard |
| EBS 유형 | gp3 |
| EBS 용량 | 8 GiB |
| Delete on termination | Yes |

※ 위 IP 주소는 프로젝트 수행 당시 할당된 주소이며, 인스턴스 종료 후에는 해당 프로젝트의 접속 주소로 사용할 수 없다.

![EC2 생성 완료](images/14_08_ec2_launch_success_1.png)
![EC2 생성 완료](images/14_08_ec2_launch_success_2.png)

### 6-2. 인스턴스 상태 확인

EC2 인스턴스 생성 후 시스템 상태 검사, 인스턴스 상태 검사 및 연결된 EBS 상태 검사를 확인하였다.

![EC2 상태 검사](images/14_09_ec2_status_check.png)

### 6-3. SSH 원격 접속

Windows PowerShell에서 SSH 명령어를 실행하여 Ubuntu 서버에 접속하였다.

```powershell
ssh -i "$HOME\.ssh\B3-1-KeyPair.pem" ubuntu@3.38.107.210
```

| 명령어 구성 | 의미 |
|---|---|
| ssh | 원격 서버 접속 |
| -i | 인증에 사용할 개인 키 파일 지정 |
| ubuntu | 원격 서버 사용자 계정 |
| 3.38.107.210 | 프로젝트 수행 당시 EC2 공인 IP |

![SSH 접속 성공](images/15_03_02_ssh_connection_success.png)

### 6-4. 외부 인터넷 통신 검증

EC2 내부에서 다음 명령어를 실행하였다.

```bash
curl https://example.com
```

외부 웹 서버로부터 HTML 응답을 수신하여 EC2의 외부 인터넷 통신이 정상적으로 수행됨을 확인하였다.

![EC2 외부 인터넷 통신 검증](images/16_01_ec2_internet_access.png)

---

## 7. Nginx 웹 서버 구축

### 7-1. Nginx 설치

Ubuntu 서버에서 패키지 목록을 갱신하고 Nginx를 설치하였다.

```bash
sudo apt update
sudo apt install -y nginx
```

### 7-2. 웹 서버 실행 상태 확인

```bash
nginx -v
systemctl status nginx --no-pager
```

Nginx가 정상적으로 실행되고 있음을 확인하였다.

![Nginx 서비스 실행 상태](images/17_01_nginx_service_status.png)

### 7-3. 포트 및 프로세스 확인

```bash
sudo ss -ltnp
```

Nginx가 TCP 80번 포트에서 LISTEN 상태이며, SSH 서비스가 TCP 22번 포트에서 LISTEN 상태임을 확인하였다.

![Nginx 포트 확인](images/17_02_nginx_port_listen.png)

### 7-4. 서버 내부 HTTP 통신 검증

```bash
curl -I http://localhost
```

**실행 결과**

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

서버 내부에서 HTTP 요청을 정상적으로 처리하는 것을 확인하였다.

![Nginx HTTP 200 응답](images/17_03_nginx_http_200.png)

### 7-5. 외부 HTTP 접속 검증

로컬 컴퓨터의 웹 브라우저에서 EC2 공인 IP를 이용하여 Nginx 기본 페이지에 접속하였다.

![Nginx 외부 접속 성공](images/17_04_nginx_external_access.png)

---

## 8. 웹 페이지 제작 및 배포

### 8-1. 웹 페이지 제작

HTML과 CSS를 이용하여 영화 포스터를 표시하는 간단한 웹 페이지를 제작하였다.

| 파일 | 역할 |
|---|---|
| web/index.html | 웹 페이지 구조 및 디자인 |
| web/poster.jpg | 웹 페이지에 표시되는 영화 포스터 |

### 8-2. SCP를 이용한 파일 전송

Windows PowerShell에서 SCP 명령어를 사용하여 웹 페이지 파일을 EC2 인스턴스로 전송하였다.

```powershell
scp -i "$HOME\.ssh\B3-1-KeyPair.pem" .\web\index.html .\web\poster.jpg ubuntu@3.38.107.210:/home/ubuntu/
```

![SCP 파일 전송](images/18_01_scp_file_transfer.png)

### 8-3. Nginx 웹 서비스 디렉터리에 배포

전송된 파일을 Nginx의 기본 웹 서비스 디렉터리로 복사하였다.

```bash
sudo cp /home/ubuntu/index.html /home/ubuntu/poster.jpg /var/www/html/
```

파일이 정상적으로 복사되었는지 확인하였다.

```bash
ls -lh /var/www/html/
```

![웹 서비스 파일 배포](images/18_02_web_files_deployed.png)

### 8-4. 배포 파일 검증

HTML 파일과 이미지 파일의 HTTP 응답을 확인하였다.

```bash
curl -i http://localhost
curl -I http://localhost/poster.jpg
```

![HTML 파일 응답 확인](images/18_03_web_html_verified.png)

![이미지 파일 응답 확인](images/18_04_web_image_verified.png)

---

## 9. 최종 웹 서비스 외부 접속 검증

### 9-1. 검증 방법

과제에서 요구하는 외부 접속 검증 방법 중 웹 브라우저를 통한 HTTP 접속 방식을 선택하였다.

| 항목 | 검증 내용 |
|---|---|
| 접속 방식 | 외부 웹 브라우저 |
| 프로토콜 | HTTP |
| 서비스 포트 | TCP 80 |
| 접속 주소 | http://3.38.107.210 |
| 검증 결과 | 정상 접속 성공 |
| 현재 서비스 상태 | EC2 종료로 서비스 종료 |

### 9-2. 최종 웹 서비스 실행 화면

![최종 웹 서비스 외부 접속 성공](images/18_05_final_web_service.png)

외부 웹 브라우저에서 제작한 웹 페이지의 제목, 영화 포스터, 배경 디자인 및 하단 문구가 정상적으로 표시되는 것을 확인하였다.

### 9-3. 외부 요청 처리 흐름

1. 외부 사용자가 웹 브라우저에 EC2 공인 IP를 입력한다.
2. HTTP 요청이 AWS Internet Gateway를 통해 VPC로 전달된다.
3. Internet Gateway의 공인 IPv4와 사설 IPv4 간 주소 변환을 통해 EC2로 전달된다.
4. Security Group의 인바운드 규칙에 따라 TCP 80번 포트 접근이 허용된다.
5. EC2에서 실행 중인 Nginx가 HTTP 요청을 처리한다.
6. Nginx가 웹 페이지 및 이미지 파일을 응답한다.
7. Public Subnet의 Route Table과 Internet Gateway를 통해 응답이 외부 사용자에게 전달된다.
8. 사용자의 웹 브라우저에 웹 페이지가 표시된다.

Security Group은 상태 저장(Stateful) 방식이므로 허용된 요청에 대한 응답 트래픽은 별도의 반대 방향 허용 규칙 없이 반환될 수 있다.

---

## 10. 트러블슈팅

인프라 구축 과정에서 발생한 권한 및 SSH 접속 오류를 분석하고 해결하였다.

| 구분 | 발생 문제 | 원인 또는 원인 후보 | 해결 방법 | 결과 |
|---|---|---|---|---|
| Case 01 | VPC 생성 후 리소스 조회 오류 | IAM 조회 권한 부족 | EC2 Describe 권한 보완 | 해결 |
| Case 02 | EC2 생성 중 Security Group 조회 오류 | GetSecurityGroupsForVpc 권한 누락 | 해당 IAM 권한 추가 | 해결 |
| Case 03 | SSH 최초 접속 중 Connection aborted | 일시적 통신 중단 등 추정 | 동일한 SSH 명령어로 재접속 | 해결 |

SSH 접속 오류의 정확한 원인은 확정하지 못하였으나, 별도의 네트워크 및 권한 설정 변경 없이 재접속에 성공하였다.

각 사례에 대한 증상, 원인 가설, 확인 과정, 조치, 결과 및 재발 방지 방안은 별도의 문서로 작성하였다.

[트러블슈팅 상세 문서](docs/troubleshooting.md)

---

## 11. 리소스 정리 및 비용 확인

### 11-1. 리소스 삭제 순서

웹 서비스 외부 접속 검증 및 증빙 자료 확보 후 리소스 간 의존 관계를 고려하여 삭제하였다.

```text
EC2 인스턴스 종료
    ↓
EBS 볼륨 삭제 확인
    ↓
Security Group 삭제
    ↓
Route Table 연결 해제 및 삭제
    ↓
Subnet 삭제
    ↓
Internet Gateway 연결 해제 및 삭제
    ↓
VPC 삭제
    ↓
AWS Key Pair 삭제
    ↓
로컬 SSH 개인 키 삭제
    ↓
잔여 리소스 및 비용 확인
```

### 11-2. 최종 잔여 리소스 확인

| 리소스 | 최종 상태 |
|---|---|
| 실행 중인 EC2 | 0개 |
| EBS 볼륨 | 0개 |
| EBS 스냅샷 | 0개 |
| Elastic IP | 0개 |
| Key Pair | 0개 |
| NAT Gateway | 0개 |
| Load Balancer | 0개 |
| Auto Scaling 그룹 | 0개 |
| RDS 데이터베이스 | 0개 |
| 프로젝트 VPC | 삭제 완료 |
| 프로젝트 Subnet | 삭제 완료 |
| 프로젝트 Route Table | 삭제 완료 |
| 프로젝트 Internet Gateway | 삭제 완료 |
| 프로젝트 Security Group | 삭제 완료 |
| 기존 Default VPC | 유지 |
| IAM 사용자 및 정책 | 유지 |

![EC2 잔여 리소스 최종 확인](images/20_11_01_root_ec2_remaining_resources.webp)

![VPC 잔여 리소스 확인](images/20_09_02_vpc_remaining_resources_1.png)
![VPC 잔여 리소스 확인](images/20_09_02_vpc_remaining_resources_2.png)

### 11-3. 비용 및 크레딧 확인

| 항목 | 확인 결과 |
|---|---|
| 확인 일자 | 2026년 12월 28일 |
| 12월 예상 청구 금액 | USD 0.00 |
| 총 사용 가능 크레딧 | USD 120.00 |
| EC2 대시보드 잔여 크레딧 | USD 119.999936 |
| 무료 플랜 잔여 기간 | 176일 |
| 무료 플랜 종료 예정일 | 2027년 6월 22일 |

![AWS 예상 청구 금액](images/20_10_01_billing_summary.png)

![AWS 무료 크레딧 확인](images/20_10_03_credit_balance.png)

비용 및 크레딧 정보는 반영이 지연될 수 있으므로 확인 시점의 예상 청구 금액을 기준으로 기록하였다.

서비스 사용 비용이 전혀 발생하지 않았거나 최종 청구 금액이 확정되었다는 의미는 아니다.

잔여 리소스 점검 범위는 서울 리전의 프로젝트 관련 리소스이다.

[리소스 정리 체크리스트 및 비용 확인 문서](docs/cleanup-checklist.md)

---

## 12. Repository 구성

```text
repository/
├── README.md
├── docs/
│   ├── architecture.png
│   ├── security.md
│   ├── troubleshooting.md
│   └── cleanup-checklist.md
├── images/
│   └── AWS 구축 및 검증 증빙 이미지
└── web/
    ├── index.html
    └── poster.jpg
```

---

## 13. 프로젝트 결과물

| 결과물 | 내용 | 파일 |
|---|---|---|
| 아키텍처 구성도 | AWS 리소스 구성 및 통신 흐름 | [architecture.png](docs/architecture.png) |
| 외부 접속 증빙 | 최종 웹 페이지 접속 성공 화면 | [외부 접속 증빙](images/18_05_final_web_service.png) |
| 보안 설정 문서 | IAM, MFA, Security Group 및 SSH 보안 | [security.md](docs/security.md) |
| 트러블슈팅 문서 | 권한 및 SSH 접속 오류 분석 | [troubleshooting.md](docs/troubleshooting.md) |
| 리소스 정리 문서 | 삭제 과정, 잔여 리소스 및 비용 확인 | [cleanup-checklist.md](docs/cleanup-checklist.md) |
| 웹 페이지 소스 | HTML 및 CSS | [index.html](web/index.html) |

---

## 14. 프로젝트를 통해 학습한 내용

### 14-1. 클라우드 인프라

- AWS에서 가상 네트워크와 가상 서버를 생성하는 방법
- VPC, Subnet, Internet Gateway 및 Route Table의 역할과 관계
- EC2와 EBS의 역할 및 리소스 생명주기
- 공인 IP와 사설 IP의 차이
- CIDR 및 최장 접두사 일치 원리

### 14-2. 보안 및 접근 제어

- Root 계정과 IAM 사용자의 역할 차이
- IAM 최소권한 원칙 및 정책 구성
- MFA를 통한 계정 보안 강화
- Security Group을 이용한 포트 및 접근 IP 제한
- SSH 공개 키 기반 인증 및 개인 키 관리

### 14-3. 웹 서비스 구축 및 운영

- SSH를 이용한 원격 서버 관리
- SCP를 이용한 파일 전송
- Ubuntu 환경에서 Nginx 설치 및 실행
- HTTP 요청 및 응답 구조
- 프로세스와 LISTEN 포트의 관계
- 서버 내부 통신과 외부 접속 검증의 차이

### 14-4. 문제 해결 및 비용 관리

- 오류 메시지를 기반으로 IAM 권한 문제 분석
- 문제의 원인 가설 수립 및 검증
- AWS 리소스 간 의존 관계에 따른 삭제 순서
- 잔여 리소스 확인을 통한 추가 비용 발생 방지
- AWS 서비스 사용 비용과 크레딧 및 실제 청구 금액의 차이

---

## 15. 향후 개선 방향

- 도메인 및 HTTPS 적용
- IAM 개별 리소스 단위 권한 제한
- EBS 볼륨 암호화 적용
- Security Group 아웃바운드 규칙 세분화
- 웹 서버 로그 분석 및 모니터링 자동화
- 인프라 구축 및 배포 과정 자동화
- AWS 비용 모니터링 및 예산 알림 설정

---

## 16. 최종 결과

AWS 서울 리전에서 VPC 기반의 웹 서비스 인프라를 직접 구축하고, EC2 인스턴스에 Nginx 웹 서버를 설치하여 외부에서 접속 가능한 웹 페이지를 배포하였다.

IAM 권한 정책과 Security Group을 적용하여 AWS 리소스 관리 권한 및 네트워크 접근을 제어하였으며, 구축 과정에서 발생한 오류를 분석하고 해결하였다.

웹 서비스의 정상 동작을 검증한 후 프로젝트에서 생성한 인프라 리소스를 정리하고 잔여 리소스 및 예상 청구 금액을 확인하였다.

이를 통해 클라우드 인프라의 구성, 네트워크 통신, 접근 제어, 웹 서비스 배포, 문제 해결 및 리소스 관리의 전체 과정을 학습하였다.

**프로젝트 수행 완료**

※ 현재 EC2 인스턴스 및 프로젝트 네트워크는 삭제된 상태이며, 웹 서비스의 정상 동작 여부는 프로젝트 수행 당시 확보한 증빙 자료를 통해 확인할 수 있다.