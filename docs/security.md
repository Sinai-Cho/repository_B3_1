# 보안 및 IAM 설정 내역

## 1. IAM 사용자 및 접근 권한 관리

AWS 리소스 관리 시 Root 계정의 사용을 최소화하기 위해 별도의 IAM 사용자를 생성하였다.

| 구분 | 설정 내용 |
|---|---|
| IAM 사용자 | B3-1-Sinai |
| 권한 정책 | B3-1-Custom-Policy |
| 허용 리전 | ap-northeast-2 (서울) |
| MFA | Root 및 IAM 사용자 등록 완료 |
| Access Key | 생성하지 않음 |
| AdministratorAccess | 부여하지 않음 |
| EC2 Instance Profile | 미사용 |

### 권한 정책 구성

| 정책 구분(Sid) | 허용 작업 |
|---|---|
| ReadResources | EC2 관련 리소스 조회 |
| ManageNetwork | VPC, Subnet, IGW, Route Table 관리 |
| ManageSecurityGroup | 보안 그룹 및 규칙 관리 |
| ManageCompute | EC2 인스턴스 생성, 실행, 중지, 종료 |
| ManageStorage | EBS 볼륨 삭제 |
| ManageKeyPair | Key Pair 생성 및 삭제 |
| ManageTags | 리소스 태그 생성 및 삭제 |

모든 사용자 정의 정책의 Statement에 `aws:RequestedRegion` 조건을 적용하여 서울 리전으로 작업 범위를 제한하였다.

### 최소권한 적용 및 한계

- 과제 수행에 필요한 리소스 관리 권한을 중심으로 정책을 구성하였다.
- S3, RDS 등 과제와 무관한 서비스의 관리 권한을 부여하지 않았다.
- AWS 콘솔의 리소스 조회 과정에서 발생한 권한 오류를 해결하기 위해 `ec2:Describe*` 및 `ec2:GetSecurityGroupsForVpc` 조회 권한을 허용하였다.
- 조회 권한은 최초 설계보다 확대되었으나 생성, 수정, 삭제 권한은 개별 작업 단위로 제한하였다.
- Resource를 `*`로 지정하였으므로 개별 리소스 단위의 권한 제한까지 적용한 것은 아니다.

## 2. Security Group 설정

- 보안 그룹명: B3-1-Web-SG
- 적용 VPC: B3-1-VPC
- 적용 인스턴스: B3-1-Web-EC2

### 인바운드 규칙

| 유형 | 프로토콜 | 포트 | 소스 | 목적 |
|---|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 | 외부 웹서비스 접속 |
| SSH | TCP | 22 | 관리자 공인 IP/32 | 관리자 원격 접속 및 파일 전송 |

### 아웃바운드 규칙

| 유형 | 프로토콜 | 포트 | 대상 |
|---|---|---|---|
| All traffic | All | All | 0.0.0.0/0 |

### 보안 설정 목적

- 웹서비스 제공에 필요한 HTTP 80번 포트만 모든 IPv4 주소에 공개하였다.
- SSH 22번 포트는 관리자의 공인 IP로 접근을 제한하였다.
- 모든 인바운드 포트를 외부에 개방하지 않았다.
- 패키지 설치 및 외부 인터넷 통신을 위해 아웃바운드 통신을 허용하였다.

## 3. SSH Key Pair 설정

| 구분 | 설정 내용 |
|---|---|
| Key Pair 이름 | B3-1-KeyPair |
| 키 유형 | RSA |
| 개인 키 형식 | PEM |
| 개인 키 저장 위치 | Windows 사용자 홈 디렉터리의 .ssh 폴더 |
| 원격 접속 계정 | ubuntu |
| 접속 포트 | TCP 22 |

### 개인 키 보호 조치

- 개인 키를 프로젝트 Repository 외부에 저장하였다.
- Windows의 icacls 명령어를 이용하여 파일 권한을 설정하였다.
- 상속된 접근 권한을 제거하였다.
- 일반 사용자 본인에게 읽기 권한을 부여하였다.
- SYSTEM 및 Administrators의 기존 관리 권한은 유지하였다.
- 개인 키를 GitHub에 업로드하지 않는다.

SSH 최초 접속 시 AWS EC2 시스템 로그의 호스트 키 지문과 SSH 클라이언트에 표시된 지문을 비교하여 서버의 신원을 확인하였다.

## 4. 추가 보안 설정

- EC2에 불필요한 IAM Instance Profile을 연결하지 않았다.
- IPv6 주소를 할당하지 않았다.
- Elastic IP를 별도로 생성하지 않았다.
- AWS 관리 작업과 Ubuntu 서버 관리 작업을 구분하였다.

## 5. 보안 설정의 한계 및 개선 방향

이번 과제는 기초 웹서비스 인프라 구축을 목적으로 하므로 다음 항목은 적용하지 않았다.

- HTTPS 및 TLS 인증서
- EBS 볼륨 암호화
- 개별 AWS 리소스 단위의 IAM 권한 제한
- 목적지 및 포트 단위의 아웃바운드 통신 제한

실제 운영 환경에서는 위 항목을 추가 적용하여 보안 수준을 강화할 필요가 있다.

## 6. 검증 결과

- IAM 사용자 AWS 콘솔 접속 성공
- IAM 권한 제한에 따른 Access Denied 확인
- Root 및 IAM 사용자 MFA 등록 확인
- Security Group 인바운드 및 아웃바운드 규칙 확인
- SSH Key Pair를 이용한 EC2 원격 접속 성공
- SCP를 이용한 웹페이지 파일 전송 성공
- HTTP 80번 포트를 통한 외부 웹서비스 접속 성공