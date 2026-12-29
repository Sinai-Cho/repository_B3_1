# 트러블슈팅 기록

## 1. VPC 리소스 조회 권한 오류

### 1-1. 증상

IAM 사용자로 VPC를 생성한 후 VPC 상세 정보 및 리소스 맵을 조회하는 과정에서 Access Denied 오류가 발생하였다.

VPC 자체는 정상적으로 생성되었으나 일부 리소스 정보를 조회할 수 없었다.

### 1-2. 원인 가설

- IAM 사용자에게 필요한 EC2 관련 조회 권한이 누락되었을 가능성
- AWS 콘솔에서 VPC 조회 시 연관된 네트워크 리소스의 정보도 함께 요청할 가능성

### 1-3. 확인

AWS 콘솔의 오류 메시지를 확인한 결과 다음 권한이 누락되어 있었다.

| 누락된 권한 | 역할 |
|---|---|
| `ec2:DescribeNatGateways` | NAT Gateway 정보 조회 |
| `ec2:DescribeDhcpOptions` | DHCP 옵션 정보 조회 |
| `ec2:DescribeEgressOnlyInternetGateways` | IPv6 송신 전용 인터넷 게이트웨이 조회 |
| `ec2:DescribeVpcEndpoints` | VPC Endpoint 정보 조회 |

오류 메시지의 `no identity-based policy allows the action` 문구를 통해 IAM 정책에 해당 작업을 허용하는 권한이 없음을 확인하였다.

### 1-4. 조치

1. Root 계정으로 접속하여 IAM 정책 수정 화면으로 이동하였다.
2. `B3-1-Custom-Policy`의 ReadResources 항목에 누락된 조회 권한을 추가하였다.
3. 개별 권한을 추가한 이후에도 다른 조회 권한 오류가 반복적으로 발생하였다.
4. EC2 관련 조회 권한을 `ec2:Describe*`로 변경하였다.
5. 서울 리전 제한 조건과 기존 생성, 수정, 삭제 권한은 유지하였다.

변경된 정책의 주요 내용은 다음과 같다.

```json
{
    "Sid": "ReadResources",
    "Effect": "Allow",
    "Action": [
        "ec2:Describe*"
    ],
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "aws:RequestedRegion": "ap-northeast-2"
        }
    }
}
```

### 1-5. 결과

IAM 사용자로 다시 로그인하여 VPC 상세 정보 및 리소스 맵을 정상적으로 조회할 수 있음을 확인하였다.

VPC를 삭제하거나 다시 생성하지 않고 IAM 정책 수정만으로 문제를 해결하였다.

### 1-6. 재발 방지 및 개선 방향

- AWS 콘솔에서 특정 리소스를 조회할 때 연관된 리소스의 조회 권한도 필요할 수 있음을 고려한다.
- 오류 메시지에서 누락된 Action을 확인한 후 권한 정책을 수정한다.
- 권한 오류 해결을 위해 AdministratorAccess를 부여하지 않는다.
- 조회 권한과 생성, 수정, 삭제 권한을 구분하여 관리한다.
- 실제 운영 환경에서는 필요한 조회 작업을 분석하여 와일드카드 사용 범위를 축소한다.

### 1-7. 증빙 자료

- evidence 폴더의 08번 VPC 생성 및 IAM 정책 수정 관련 이미지

---

## 2. EC2 생성 시 Security Group 조회 권한 오류

### 2-1. 증상

EC2 인스턴스 생성 과정에서 기존에 생성한 Security Group을 선택하였으나 권한 관련 경고 메시지가 발생하였다.

### 2-2. 원인 가설

- Security Group 조회 또는 검증에 필요한 IAM 권한이 누락되었을 가능성
- 기존에 설정한 `ec2:Describe*` 권한에 포함되지 않는 조회 작업일 가능성

### 2-3. 확인

AWS 콘솔의 경고 메시지를 통해 다음 권한이 누락되어 있음을 확인하였다.

```text
ec2:GetSecurityGroupsForVpc
```

해당 작업은 `Describe`가 아닌 `Get`으로 시작하므로 기존 `ec2:Describe*` 권한에 포함되지 않았다.

### 2-4. 조치

Root 계정으로 IAM 정책을 수정하여 ReadResources 항목에 `ec2:GetSecurityGroupsForVpc` 권한을 추가하였다.

```json
{
    "Sid": "ReadResources",
    "Effect": "Allow",
    "Action": [
        "ec2:Describe*",
        "ec2:GetSecurityGroupsForVpc"
    ],
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "aws:RequestedRegion": "ap-northeast-2"
        }
    }
}
```

기존 리전 제한 및 다른 권한 정책은 변경하지 않았다.

### 2-5. 결과

IAM 사용자의 EC2 생성 화면에서 Security Group을 다시 선택한 결과 경고 메시지가 사라졌다.

이후 기존 Security Group을 적용하여 EC2 인스턴스를 정상적으로 생성하였다.

### 2-6. 재발 방지 및 개선 방향

- IAM Action의 이름과 와일드카드 적용 범위를 정확하게 확인한다.
- Describe 권한과 Get 권한이 서로 다른 작업임을 고려한다.
- 권한 오류 발생 시 전체 권한을 확대하지 않고 필요한 개별 Action을 추가한다.

### 2-7. 증빙 자료

![보안 그룹 에러](../images/14_04_01_ec2_security_group_error.png)
![정책 수정](../images/14_04_02_iam_policy_updated.png)
![수정 결과](../images/14_04_03_ec2_security_group_resolved.png)

---

## 3. 최초 SSH 접속 중 연결 중단

### 3-1. 증상

최초 접속시 시스템로그와 호스트 키 지문 대조해서 맞는 것을 확인했다.

EC2
 └─ 인스턴스
     └─ B3-1-Web-EC2
         └─ 작업(Actions)
             └─ 모니터링 및 문제 해결
                 └─ 시스템 로그 가져오기


![키대조](../images/keyvskey.png)

Windows PowerShell에서 SSH를 이용하여 EC2에 최초 접속하는 과정에서 호스트 키 등록 후 연결이 중단되었다.

```text
Warning: Permanently added '3.38.107.210' (ED25519) to the list of known hosts.

ssh_dispatch_run_fatal: Connection to 3.38.107.210 port 22: Connection aborted
```
![ssh 에러](../images/15_03_01_ssh_connection_error.png)

### 3-2. 원인 가설

- 호스트 키 확인 과정에서 접속 대기 시간이 길어졌을 가능성
- 일시적인 네트워크 연결 중단 가능성
- SSH 인증 또는 연결 과정에서 일시적인 문제가 발생했을 가능성

### 3-3. 확인

- EC2 시스템 상태 검사 통과 확인
- Security Group의 SSH 22번 포트 허용 설정 확인
- SSH 클라이언트에서 서버의 호스트 키 지문 수신 확인
- AWS EC2 시스템 로그의 호스트 키 지문과 일치 여부 확인
- 호스트 키가 known_hosts에 등록되었다는 메시지 확인

호스트 키 확인 단계까지 진행되었으므로 최초 TCP 연결은 이루어진 것으로 판단하였다.

### 3-4. 조치

Security Group 및 개인 키 파일의 권한을 변경하지 않고 동일한 SSH 명령어를 다시 실행하였다.

```powershell
ssh -i "$HOME\.ssh\B3-1-KeyPair.pem" ubuntu@3.38.107.210
```

### 3-5. 결과

EC2의 Ubuntu 운영체제에 정상적으로 접속하였다.

```text
Welcome to Ubuntu 24.04.5 LTS

ubuntu@ip-10-0-1-18:~$
```
![ssh 성공](../images/15_03_02_ssh_connection_success.png)

이후 Ubuntu 명령어 실행, 외부 인터넷 통신, Nginx 설치 및 SCP 파일 전송까지 정상적으로 수행하였다.

단, 최초 연결이 중단된 정확한 원인은 확인하지 못하였다. 재접속에 성공하였다는 사실만으로 특정 원인을 확정하지 않았다.

### 3-6. 재발 방지 및 개선 방향

- SSH 최초 접속 시 서버의 호스트 키 지문을 사전에 확인한다.
- 일시적인 연결 오류가 발생하면 동일한 설정으로 재접속을 시도한다.
- 오류가 반복될 경우 다음 항목을 순서대로 확인한다.

  1. EC2 실행 상태 및 상태 검사
  2. 퍼블릭 IP 주소
  3. Security Group의 SSH 허용 규칙
  4. 관리자 공인 IP 변경 여부
  5. 개인 키 파일 및 접근