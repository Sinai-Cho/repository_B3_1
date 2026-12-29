# AWS 리소스 정리 체크리스트

## 1. 정리 목적

웹 서비스 인프라 구축 및 외부 접속 검증을 완료한 후, 불필요한 AWS 리소스를 삭제하여 추가 비용 발생을 방지한다.

- 프로젝트: B3-1 웹 서비스 인프라 구축
- 작업 리전: Asia Pacific (Seoul), ap-northeast-2
- 정리 일자: 2026년 12월 28일
- 정리 대상: 본 프로젝트에서 생성한 AWS 리소스 및 로컬 SSH 개인 키
- 기존 Default VPC 및 기본 네트워크 리소스는 유지한다.

## 2. 리소스 삭제 전 확인

리소스를 삭제하면 기존 웹 서비스에 접속할 수 없으므로 필요한 결과물과 증빙 자료를 사전에 확보하였다.

- [x] 웹 서비스 외부 접속 검증 및 캡처
- [x] HTML 및 이미지 원본 파일 보관
- [x] 아키텍처 다이어그램 작성
- [x] 보안 설정 및 IAM 정책 관련 증빙 확보
- [x] 트러블슈팅 문서 작성
- [x] AWS 리소스 설정 관련 증빙 확보
- [x] EC2 SSH 접속 종료

## 3. 리소스 삭제 순서

리소스 간 의존 관계를 고려하여 다음 순서로 삭제하였다.

1. EC2 인스턴스 종료
2. EBS 볼륨 자동 삭제 확인
3. Security Group 삭제
4. Route Table의 Subnet 연결 해제 및 삭제
5. Subnet 삭제
6. Internet Gateway의 VPC 연결 해제
7. Internet Gateway 삭제
8. VPC 삭제
9. AWS Key Pair 삭제
10. 로컬 SSH 개인 키 삭제
11. 잔여 리소스 확인
12. 비용 및 크레딧 확인

## 4. 리소스 삭제 수행 내역

### 4-1. EC2 인스턴스 종료

- [x] B3-1-Web-EC2 인스턴스 종료
- [x] 인스턴스 상태 Terminated 확인
- [x] 실행 중인 인스턴스 0개 확인

인스턴스를 중지(Stop)하는 것이 아닌 종료(Terminate)하여 프로젝트에서 사용한 가상 서버를 제거하였다.

**증빙 자료**

![EC2 인스턴스 종료](../images/20_01_ec2_terminated.png)

### 4-2. EBS 볼륨 삭제 확인

- [x] EC2에 연결된 8 GiB gp3 루트 볼륨 삭제 확인
- [x] 서울 리전 내 잔여 EBS 볼륨 0개 확인

EC2의 Delete on termination 설정이 활성화되어 있어 인스턴스 종료 시 루트 볼륨도 함께 삭제되었다.

**증빙 자료**

![EBS 볼륨 삭제 확인](../images/20_02_ebs_deleted.png)

### 4-3. Security Group 삭제

- [x] B3-1-Web-SG 삭제
- [x] 기존 Default VPC의 기본 Security Group 유지

EC2 인스턴스를 종료한 후 프로젝트에서 사용한 보안 그룹을 삭제하였다.

**증빙 자료**

![Security Group 삭제](../images/20_03_security_group_deleted.png)

### 4-4. Route Table 삭제

- [x] B3-1-Public-RT와 Public Subnet의 연결 해제
- [x] B3-1-Public-RT 삭제

Subnet과 사용자 정의 Route Table의 연결을 해제한 후 Route Table을 삭제하였다.

연결 해제 과정의 별도 캡처는 확보하지 못하였으며, 최종 삭제 결과를 증빙으로 남겼다.

**증빙 자료**

![Route Table 삭제](../images/20_04_02_route_table_deleted.png)

### 4-5. Subnet 삭제

- [x] B3-1-Public-Subnet 삭제

프로젝트에서 생성한 Public Subnet을 삭제하였다.

| 항목 | 설정값 |
|---|---|
| Subnet 이름 | B3-1-Public-Subnet |
| IPv4 CIDR | 10.0.1.0/24 |
| 가용 영역 | ap-northeast-2a |

**증빙 자료**

![Subnet 삭제](../images/20_05_subnet_deleted.png)

### 4-6. Internet Gateway 연결 해제 및 삭제

- [x] B3-1-IGW와 B3-1-VPC의 연결 해제
- [x] Internet Gateway의 Detached 상태 확인
- [x] B3-1-IGW 삭제

Internet Gateway는 VPC에 연결된 상태에서 바로 삭제할 수 없으므로 연결을 먼저 해제한 후 삭제하였다.

**증빙 자료**

![Internet Gateway 연결 해제](../images/20_06_01_igw_detached.png)

![Internet Gateway 삭제](../images/20_06_02_igw_deleted.png)

### 4-7. VPC 삭제

- [x] B3-1-VPC 삭제
- [x] 프로젝트 VPC의 기본 네트워크 리소스 정리
- [x] 기존 Default VPC 유지

| 항목 | 설정값 |
|---|---|
| VPC 이름 | B3-1-VPC |
| IPv4 CIDR | 10.0.0.0/16 |
| 리전 | ap-northeast-2 |

프로젝트 VPC에 연결된 리소스를 정리한 후 VPC를 삭제하였다.

VPC 생성 시 자동으로 생성된 기본 Route Table, Security Group, Network ACL도 해당 VPC 삭제 과정에서 함께 정리된다.

**증빙 자료**

![VPC 삭제 대상 확인](../images/20_07_01_vpc_delete_review.png)
![VPC 삭제 대상 확인](../images/20_07_01_vpc_delete_review_2.png)

### 4-8. AWS Key Pair 삭제

- [x] B3-1-KeyPair 삭제
- [x] 서울 리전 내 잔여 Key Pair 0개 확인

EC2 SSH 접속에 사용했던 AWS Key Pair를 삭제하였다.

**증빙 자료**

![AWS Key Pair 삭제](../images/20_08_01_key_pair_deleted.png)

### 4-9. 로컬 SSH 개인 키 삭제

- [x] Windows에 저장된 개인 키 파일 존재 확인
- [x] 개인 키 파일의 사용자 접근 권한 복원
- [x] 개인 키 파일 삭제
- [x] Test-Path 명령어를 통한 삭제 확인

AWS에서 Key Pair를 삭제하더라도 로컬 컴퓨터에 저장된 개인 키 파일은 자동으로 삭제되지 않으므로 별도로 삭제하였다.

**실행 명령어**

```powershell
Test-Path "$HOME\.ssh\B3-1-KeyPair.pem"

icacls "$HOME\.ssh\B3-1-KeyPair.pem" /grant:r "$($env:USERDOMAIN)\$($env:USERNAME):F"

Remove-Item "$HOME\.ssh\B3-1-KeyPair.pem"

Test-Path "$HOME\.ssh\B3-1-KeyPair.pem"
```

※ 사용자 계정명은 환경 변수를 이용한 형태로 표기하였다.

**최종 확인 결과**

```text
False
```

지정된 경로에 개인 키 파일이 존재하지 않음을 확인하였다. 다른 SSH 접속 정보의 손실을 방지하기 위해 `.ssh` 폴더 자체는 삭제하지 않았다.

**증빙 자료**

![로컬 SSH 개인 키 삭제](../images/20_08_02_local_private_key_deleted.png)

## 5. 잔여 리소스 확인

### 5-1. EC2 관련 리소스

IAM 계정과 Root 계정에서 EC2 대시보드를 확인하였다.

IAM 계정에서는 로드 밸런서 및 Auto Scaling 그룹의 조회 권한이 제한되어 있어 해당 항목은 Root 계정에서 추가 확인하였다.

| 리소스 | 잔여 수량 | 확인 결과 |
|---|---:|---|
| 실행 중인 인스턴스 | 0 | 정상 |
| 전체 인스턴스 | 1 | 종료된 인스턴스 |
| Security Group | 1 | Default VPC 기본 보안 그룹 |
| EBS 볼륨 | 0 | 정상 |
| EBS 스냅샷 | 0 | 정상 |
| Elastic IP | 0 | 정상 |
| Key Pair | 0 | 정상 |
| Load Balancer | 0 | 정상 |
| Auto Scaling 그룹 | 0 | 정상 |
| 배치 그룹 | 0 | 정상 |
| 용량 예약 | 0 | 정상 |
| 전용 호스트 | 0 | 정상 |

종료된 EC2 인스턴스는 일정 시간 동안 콘솔 목록에 표시될 수 있다.

**IAM 계정 확인 결과**

![IAM 계정 EC2 잔여 리소스 확인](../images/20_09_01_ec2_remaining_resources.png)

**Root 계정 확인 결과**

![Root 계정 EC2 잔여 리소스 확인](../images/20_11_01_root_ec2_remaining_resources.png)

### 5-2. VPC 관련 리소스

| 리소스 | 확인 결과 |
|---|---|
| B3-1-VPC | 삭제 완료 |
| B3-1-Public-Subnet | 삭제 완료 |
| B3-1-Public-RT | 삭제 완료 |
| B3-1-IGW | 삭제 완료 |
| NAT Gateway | 생성하지 않음 / 잔여 0개 |
| VPC Endpoint | 생성하지 않음 / 잔여 0개 |
| Default VPC | 유지 |

**증빙 자료**

![VPC 잔여 리소스 확인](../images/20_09_02_vpc_remaining_resources_1.png)
![VPC 잔여 리소스 확인](../images/20_09_02_vpc_remaining_resources_2.png)

### 5-3. RDS 관련 리소스

- [x] 프로젝트에서 RDS를 생성하지 않았음을 확인
- [x] 서울 리전 내 RDS 데이터베이스 0개 확인

**증빙 자료**

![RDS 잔여 리소스 확인](../images/20_11_02_root_rds_remaining_resources.png)

## 6. 비용 및 결제 내역 확인

### 6-1. IAM 계정의 비용 조회 제한

IAM 계정에는 프로젝트 수행에 필요한 EC2 및 VPC 관련 권한을 부여하였으며, 비용 및 결제 정보 조회 권한은 부여하지 않았다.

이에 따라 비용 확인은 Root 계정으로 전환하여 수행하였다.

### 6-2. AWS 예상 청구 금액

| 항목 | 확인 결과 |
|---|---|
| 확인 일자 | 2026년 12월 28일 |
| 결제 기간 | 2026.12.01 ~ 2026.12.31 |
| 예상 청구 금액 | USD 0.00 |
| 결제 상태 | 대기 중 |

확인 시점의 AWS 예상 청구 금액은 USD 0.00이었다.

**증빙 자료**

![AWS 예상 청구 금액](../images/20_10_01_billing_summary.png)

### 6-3. 서비스별 비용 확인

청구서에서 다음 서비스의 API 요청 기록을 확인하였다.

| 서비스 | 표시 비용 |
|---|---:|
| Amazon S3 | USD 0.00 |
| AWS Certificate Manager | USD 0.00 |
| AWS Glue | USD 0.00 |
| AWS KMS | USD 0.00 |
| AWS Secrets Manager | USD 0.00 |
| Amazon SNS | USD 0.00 |
| Amazon SQS | USD 0.00 |

API 요청 기록은 실제 리소스 생성 여부와 구분하여 판단해야 한다.

일부 서비스는 사용량이 적어 비용이 소수점 이하에서 반올림되었을 가능성이 있으며, 정확한 API 호출 원인은 별도로 분석하지 않았다.

또한 확인 시점의 청구서에는 EC2 및 VPC 관련 사용 비용이 별도로 표시되지 않았다.

**증빙 자료**

![서비스별 비용 확인](../images/20_10_02_billing_service_details.png)

### 6-4. 무료 크레딧 확인

| 항목 | 확인 결과 |
|---|---:|
| 계정 생성 당시 확인한 크레딧 | USD 100.00 |
| 총 사용 가능 크레딧 | USD 120.00 |
| 크레딧 요약 화면의 사용 금액 | USD 0.00 |
| 크레딧 요약 화면의 예상 잔여 금액 | USD 120.00 |
| EC2 대시보드의 잔여 크레딧 | USD 119.999936 |
| 총 사용 가능 크레딧과 잔액의 차이 | USD 0.000064 |
| 무료 플랜 잔여 기간 | 176일 |
| 무료 플랜 종료 예정일 | 2027.06.22 |

크레딧 요약 화면에서는 사용 금액이 USD 0.00으로 표시되었으나, EC2 대시보드에서는 소수점 이하의 미세한 잔액 차이가 확인되었다.

따라서 서비스 사용 비용이 전혀 발생하지 않았다고 단정하지 않고, 확인 시점의 예상 청구 금액이 USD 0.00이었다고 기록한다.

AWS 비용 및 크레딧 정보는 실시간으로 반영되지 않을 수 있으므로 이후 청구 내역을 재확인할 필요가 있다.

**증빙 자료**

![AWS 무료 크레딧 확인](../images/20_10_03_credit_balance.png)

## 7. 삭제하지 않은 리소스 및 설정

| 항목 | 유지 사유 |
|---|---|
| Default VPC | 기존 AWS 기본 네트워크 환경 유지 |
| Default Subnet | 기존 Default VPC 구성 유지 |
| Default Route Table | 기본 네트워크 라우팅 유지 |
| Default Internet Gateway | 기존 Default VPC 인터넷 연결 유지 |
| Default Security Group | 기본 네트워크 보안 설정 유지 |
| IAM 사용자(B3-1-Sinai) | 기존 IAM 설정 유지 및 향후 학습 활용 |
| IAM 정책(B3-1-Custom-Policy) | 프로젝트 권한 설정 보존 |
| Root 및 IAM MFA | 계정 보안 유지 |

리소스 정리의 목적은 AWS 계정의 모든 리소스를 삭제하는 것이 아니라 프로젝트에서 생성한 불필요한 인프라를 제거하는 것이다.

## 8. 최종 정리 체크리스트

| 점검 항목 | 결과 |
|---|---|
| EC2 인스턴스 종료 | 완료 |
| EBS 볼륨 삭제 확인 | 완료 |
| Security Group 삭제 | 완료 |
| Route Table 삭제 | 완료 |
| Subnet 삭제 | 완료 |
| Internet Gateway 연결 해제 및 삭제 | 완료 |
| VPC 삭제 | 완료 |
| AWS Key Pair 삭제 | 완료 |
| 로컬 SSH 개인 키 삭제 | 완료 |
| Elastic IP 잔여 여부 확인 | 완료 |
| NAT Gateway 잔여 여부 확인 | 완료 |
| Load Balancer 잔여 여부 확인 | 완료 |
| Auto Scaling 그룹 잔여 여부 확인 | 완료 |
| RDS 잔여 여부 확인 | 완료 |
| 기존 Default VPC 유지 확인 | 완료 |
| 비용 및 결제 내역 확인 | 완료 |
| 무료 크레딧 확인 | 완료 |
| 정리 과정 증빙 자료 확보 | 완료 |

## 9. 정리 결과 및 학습 내용

프로젝트에서 생성한 EC2, EBS, Security Group, Route Table, Subnet, Internet Gateway, VPC 및 Key Pair를 정리하였다.

리소스 간 의존 관계를 고려하여 삭제 순서를 결정하였으며, 삭제 후 AWS 대시보드를 통해 서울 리전의 잔여 리소스를 확인하였다.

또한 다음 사항을 학습하였다.

- EC2 인스턴스의 중지(Stop)와 종료(Terminate)의 차이
- EC2 종료 시 EBS 볼륨의 자동 삭제 조건
- VPC 구성 요소 간 의존 관계 및 삭제 순서
- AWS Key Pair와 로컬 SSH 개인 키의 독립적인 관리
- IAM 최소권한 정책에 따른 서비스 조회 제한
- AWS 서비스 사용 비용과 실제 청구 금액의 차이
- 비용 및 크레딧 정보의 반영 지연 가능성

리소스 정리 후 확인한 2026년 12월 예상 청구 금액은 USD 0.00이었다.

본 점검의 범위는 서울 리전의 프로젝트 관련 리소스이며, 다른 리전의 전체 리소스 및 월별 확정 청구 금액까지 검증한 것은 아니다.

EC2 인스턴스가 종료되었으므로 프로젝트에서 사용했던 웹 서비스는 현재 접속할 수 없는 상태이다. 외부 접속 성공 여부는 리소스 삭제 전에 확보한 증빙 자료를 통해 확인할 수 있다.