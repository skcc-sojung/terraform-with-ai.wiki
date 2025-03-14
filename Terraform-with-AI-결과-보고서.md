
# 1. 과제 개요
- 과제명: DI 본부 BoB
- 영역: Infra Provisioning with AI


현대 클라우드 인프라 구축 환경에서 Terraform은 Infrastructure as Code(IaC)의 핵심 도구로서, 복잡한 클라우드 자원을 코드로 정의하고 자동화하여 일관성 있는 인프라 배포와 관리를 가능케 합니다. "AI 혁신"이라는 전사적 키워드 속에서, 생성형 AI 도구들을 Terraform 스크립트 작성에 적극 활용한다면 Cloud 부문의 O.I(Operation Improvement)를 기대할 수 있습니다. 

그러나 현재 Cloud 부문 내 AI 도구 활용에 대한 거버넌스가 미비한 상태입니다. 이에 DI 본부에서는 AI BoB(Best Of Breed) 과제를 수행하고 있으며, 이 과제는 다양한 AI 도구들의 성능과 적합성을 평가하여 조직에 최적화된 솔루션을 선별하는 것을 목표로 합니다.

저는 2025년 OJT 프로그램의 일환으로 Cloud Architect팀의 AI/Data 파트에서 2주 동안 해당 과제 중 일부 영역에 참여하게 되었습니다. AWS Hands-On 시나리오를 활용하여 테스트를 진행하였으며, Terraform 스크립트 작성 지원 능력을 중심으로 Copilot(GPT-4o)과 Amazon Q Developer 두 가지 AI 도구를 생산성, 정확성, 편의성 측면에서 비교 분석하였습니다.

이 보고서는 해당 테스트 결과와 분석을 통해 가장 적합한 Terraform Script 관련 AI 도구 선정에 도움이 되고자 합니다.

<br/>

## 1-1. 테스트 환경
* Tool : Copilot (GPT-4o), Amazon Q Developer
* IDE: VSCode
* CSP: AWS
* Github Repo: https://github.com/skcc-sojung/terraform-with-ai

<br/>

## 1-2. 평가 기준
* 생산성(Productivity)
    * 시간 효율성(Time Efficiency) : 동일한 인프라 리소스를 생성할 때 얼만큼의 시간이 걸리는가?
    * 변경 및 확장 용이성(Scalability): 기존 인프라를 수정 및 확장할 때 얼마나 쉽게 적용할 수 있는가?
* 정확성(Accuracy & Consistency)
    * 에러 발생률(Error Rate): 배포 과정에서 발생하는 실수나 오류가 어느 정도 있는가?
    * 실행 결과 재현성(Reproducibility): 동일한 프롬프트를 입력했을 때 항상 같은 결과가 나오는가?
* 편의성(Usability)
    * 학습 곡선: 사용자(개발자, 운영자)가 얼마나 빨리 적응할 수 있는가?
    * IDE 통합성: IDE 환경(VSCode)에서 사용하기 편리한가?  
    * 프롬프트 작성: 프롬프트를 어느 정도 수준으로 작성해야 최적화된 스크립트를 얻을 수 있는가?
<br/>

***

# 2. 시나리오 설명
![image](https://github.com/user-attachments/assets/335b5ca6-a85a-4b0d-a990-ab2d116bdbed)

본 과제의 시나리오는 2025 OJT 일환으로 수행되었던 AWS 기초 교육 중 "3 Tier Web Service 구현 Hands-On" 을 활용하였습니다. AWS Native 서비스를 활용하여 고가용성 및 내결함성을 보장하는 Web 서비스 설계 및 구축을 목표로 하며 네트워크 설계, 웹 서버 구성, 데이터베이스 구성, 백업/모니터링 및 보안 구성을 다룹니다. 아키텍처 구축 순서는 아래와 같습니다.

**순서**
1. 네트워크 설계
    1. VPC 생성
    2. Subnet 생성
    3. IGW 생성
    4. NAT Gateway 생성
    5. Routing Table 생성
    6. Routing Table에 Subnet 연결
    7. Routing Table에 라우팅 작업
2. 웹 서버 구성
    1. 웹 서버 생성
    2. Target Group 생성
    3. Load Balancer 생성
3. 데이터베이스 구성
    1. 서브넷 그룹 생성
    2. RDS 생성
    3. 웹 서버와 데이터베이스 연결
    4. 통신 테스트
4. 백업/모니터링 및 보안 구성
    1. 백업 구성
    2. CloudTrail 구성
    3. 네트워크 모니터링 구성
    4. WAF 구성

<br/>

***

# 3. 테스트 수행
테스트 진행 방식은 다음과 같습니다.

* 총 4파트(네트워크 설계, 웹 서버 구성, 데이터베이스 구성, 백업/모니터링 및 보안 구성)로 나누어 한 파트씩 진행
* AWS Console에서 구축 작업 수행 (해당 내용은 간략하게 언급)
* Copilot(GPT-4o)과 Amazon Q Dev.에서 같은 프롬프트 입력 후 생성된 각각의 테라폼 스크립트로 구축 작업 수행
* 위 과정에서 발생한 시행착오 설명 및 해당 구축 업무에 더 적합했던 AI 견해 언급

<br/>

## 3-1. 네트워크 설계

![image (1)](https://github.com/user-attachments/assets/84ecd7f4-b04d-4607-92ed-deb436b1ce7c)

### a. VPC 생성

* 생성할 리소스: VPC만
* IPv4 CIDR 블록: IPv4 CIDR 수동 입력
* IPv4 CIDR: 100.0.0.0/16
* IPv6 CIDR 블록: IPv6 CIDR 블록 없음
* 테넌시: 기본값

<br/>

📌 **Console**

![image (2)](https://github.com/user-attachments/assets/9b0282ef-b466-414e-a6a2-0d9c42bd65ab)


<br/>

📌 **AI**

#### ▶ Try 1

* 프롬프트
```
Tell me how to make AWS VPC with terraform and write the script.
```
<br/>

![image (3)](https://github.com/user-attachments/assets/605dc222-e437-40a4-b234-8676625155cf)

* Amazon Q 
  - `main.tf`, `variables.tf`, `outputs.tf` 나눠서 알려줌 
  - 스크립트 설명과 명령어 입력 순서 자세함
* Copilot 
  - `main.tf` 하나의 통합된 파일로 알려 줌 
  - 요청하지 않은 다른 리소스(서브넷, IGW, 라우팅 테이블 등)까지 한 번에 생성해버림

<br/>

#### ▶ Try 2
위 방식의 답변은 리소스 옵션들이 custom 되어 있지 않아 프롬프트에 커스텀 정보 추가해서 재질의

* 프롬프트
```
Create an AWS VPC with the following specifications:
Resource to create: VPC only 
IPv4 CIDR block: Manually specify 
IPv4 CIDR: 100.0.0.0/16 
IPv6 CIDR block: None 
Tenancy: Default
```

  - 프롬프트 입력값으로 주지 않은 `tag name` 과 `region=ap-northeast-2` 만 스크립트 수동 변경 

<br/>

👏 **생성 성공**
- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-vpc

![image (4)](https://github.com/user-attachments/assets/fca8221c-16bd-46b0-a880-d98a23245ce3)

<br/>

### b. Subnet 생성

* VPC ID: osj-terraform-with-{aq|cp}-vpc

* Subnet 1
  - 서브넷 이름: osj-terraform-with-{aq|cp}-pub-a
  - 가용 영역: ap-northeast-2a
  - IPv4 CIDR 블록: 100.0.0.0/24
* Subnet 2
  - 서브넷 이름: osj-terraform-with-{aq|cp}-pub-c
  - 가용 영역: ap-northeast-2c
  - IPv4 CIDR 블록: 100.0.10.0/24
* Subnet 3
  - 서브넷 이름: osj-terraform-with-{aq|cp}-prv-ap-a
  - 가용 영역: ap-northeast-2a
  - IPv4 CIDR 블록: 100.0.20.0/24
* Subnet 4
  - 서브넷 이름: osj-terraform-with-{aq|cp}-prv-ap-c
  - 가용 영역: ap-northeast-2c
  - IPv4 CIDR 블록: 100.0.30.0/24
* Subnet 5
  - 서브넷 이름: osj-terraform-with-{aq|cp}-prv-db-a
  - 가용 영역: ap-northeast-2a
  - IPv4 CIDR 블록: 100.0.40.0/24
* Subnet 6
  - 서브넷 이름: osj-terraform-with-{aq|cp}-prv-db-c
  - 가용 영역: ap-northeast-2c
  - IPv4 CIDR 블록: 100.0.50.0/24

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/804230f2-141d-440c-97b5-3522851bee95)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script that creates AWS Subnets with the following configuration:

VPC ID: osj-terraform-with-{aq|cp}-vpc

Subnets:
Subnet 1
Name: osj-terraform-with-{aq|cp}-pub-a
Availability Zone: ap-northeast-2a
IPv4 CIDR Block: 100.0.0.0/24

/* ... */

Subnet 6
Name: osj-terraform-with-{aq|cp}-prv-db-c
Availability Zone: ap-northeast-2c
IPv4 CIDR Block: 100.0.50.0/24
```

* Amazon Q
  - 기존에 있던 스크립트 파일들을 분석하여 VPC가 이미 정의되어 있음을 파악하고 서브넷들이 해당 VPC를 참조하도록 스스로 판단하여 스크립트 생성
  - Name에 'pub'가 들어가면 자동으로 `map_public_ip_on_launch` 값 `true`로 설정 -> 기존 요청에 없었는데 자동 생성하여 오류 유발 가능
  - Reference Name을 더 구체적으로 생성해줌 (public_subnet_2a, private_app_subnet_2c ..)
  - 
* Copilot (GPT-4o)
  - VPC 생성부터 다시 스크립트 작성
  - 리소스 정보 준 대로만 정직하게 스크립트 생성 (`map_public_ip_on_launch=true` x)
  - Reference Name이 단순함 (subnet1, subnet2, ...)

<br/>

#### ▶ Try 2
반복되는 코드를 줄이고자 프롬프트 재작성.
질의 처음 문장 `Write a Terraform script` -> `Write Terraform scripts` 로 변경 후 다시 시도.

* 프롬프트
```
Write Terraform scripts that creates AWS Subnets with the following configuration:
/* ... */

```

* Amazon Q
  - `variables.tf`, `main.tf`, `outputs.tf` 로 파일 분리해서 생성해줌

![image](https://github.com/user-attachments/assets/1fdfefc9-0f46-4253-86f4-f69eebc07a5b)


* Copilot (GPT-4o)
  - 기존과 동일한 스크립트
  - 프롬프트 더 구체적으로 작성한 후 재시도

```
Can you create a Terraform configuration using a modular approach with seperate files?
```

![image](https://github.com/user-attachments/assets/096bd582-2cc3-4b7c-ba08-987e70ca7a80)

![image](https://github.com/user-attachments/assets/dd27ca9c-2806-4982-95f5-b6f089d5e34e)


<br/>

👏 **생성 성공**
- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-subnets


![image](https://github.com/user-attachments/assets/a9de506f-47a6-4753-b194-54e3cc47fb35)

<br/>

### c. IGW 생성
* 이름 태그: osj-terraform-with-{aq | cp}-igw

📌 **Console**
![image](https://github.com/user-attachments/assets/a81da1a4-10dd-4282-9ddb-a72f6142d887)


<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Generate a Terraform script to create an AWS Internet Gateway (IGW).
The Internet Gateway must include a Name tag in the format:
osj-terraform-with-{aq | cp}-igw
(Note: either "aq" or "cp" will be selected as the environment identifier.)
```

* AmzaonQ
  - configuration에 대한 상세 설명 제공
  - 이미 존재하는 VPC 생성 코드 생략
* Copilot(GPT-4o)
  - 스크립트만 제공하고 스크립트에 대한 상세 설명 생략
  - VPC, Subnet에 대한 전체 코드 제공

<br/>

👏 **생성 성공**
- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-igw

![image](https://github.com/user-attachments/assets/72d7f93c-e222-45a7-994b-6d12e19f5f7d)

<br/>

### d. NAT Gateway 생성
* 이름: osj-terraform-with-{aq | cp}-nat
* 서브넷: osj-terraform-with{aq | cp}-pub-a
* 연결 유형: public
* 탄력적 IP 할당 ID: "탄력적 IP 할당" 선택

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/d2e9d326-2757-45ec-af21-30a7ba0ccd9f)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Create a Terraform script to create an AWS NAT Gateway with the following specifications:

Name: osj-terraform-with-{aq | cp}-nat
Subnet: osj-terraform-with-{aq | cp}-pub-a
Connection type: Public
Elastic IP allocation ID: Select "Elastic IP allocation"
```

* AmazonQ
  - 생성해준 코드에 일부 에러 존재(domain = "vpc"  # Required for NAT Gateway / subnet_id = aws_subnet.subnets["public_a"].id)
  - NAT Gateway가 제대로 기능하기 위해 필요한 `route table` 리소스 선제시

![image](https://github.com/user-attachments/assets/41a0b77b-7ed2-4f6d-a137-b673cd278316)

![image](https://github.com/user-attachments/assets/6711ff3a-1a5d-43ba-b241-94d681462c83)

* Copilot(GPT-4o)
  - 생성해준 코드에 deprecated된 argument 존재(vpc is deprecated. Use domain instead.)
  - 기존에 작성된 코드까지 전부 보여줌

![image](https://github.com/user-attachments/assets/49f70fee-524f-441a-a09d-8d2df3192e3a)

<br/>

#### ▶ Try 2
AWS Console에서 NAT 게이트웨이를 생성할 때, "탄력적 IP 할당" 주황 버튼을 클릭하면 기존 계정 조직에 존재하던 탄력적 IP를 조회하여 자동 할당하게 됩니다.
위 프롬프트는 두 AI Tool 모두 ENI를 새로 생성하는 방법이기 때문에 다시 시도해보았습니다.

* 프롬프트
```
I want to create a Terraform script to create an AWS NAT Gateway.
In the AWS Console, when creating a NAT Gateway, clicking the orange "Allocate Elastic IP" button allocates a new IP address.
I want to avoid allocating a new Elastic IP in Terraform. Instead, I want to retrieve the ID of an existing Elastic IP that is already created in my AWS account and assign it to the NAT Gateway. How can I achieve this in Terraform?
```

* Amazon Q
  - `data` block 사용법과 variable로 파라미터화하여 flexible하게 스크립트 설계하는 방법 제시
* Copilot(GPT-4o)
  - 기존 스크립트에 `data` block 추가


<br/>

👏 **생성 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-natgw

![image](https://github.com/user-attachments/assets/f40d75f1-1a7c-4183-8cd0-819bd9fda53b)

<br/>

### e. Routing Table 생성
* 퍼블릭 구간 Routing Table
  - 이름: osj-terraform-with-{aq | cp}-pub-rt
  - VPC: osj-terraform-with-{aq | cp}-vpc

* 프라이빗 구간 (application) Routing Table
  - 이름: osj-terraform-with-{aq | cp}-pri-ap-rt
  - VPC: osj-terraform-with-{aq | cp}-vpc

* 프라이빗 구간 (DB) Routing Table
  - 이름: osj-terraform-with-{aq | cp}-pri-db-rt
  - VPC: osj-terraform-with-{aq | cp}-vpc

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/98c64f0f-32e6-4648-a0c5-e6aa126cf7ff)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to create the following AWS Route Tables:

1. Public Route Table
  - Name tag: osj-terraform-with-{aq | cp}-pub-rt
  - VPC: osj-terraform-with-{aq | cp}-vpc

2. Private Route Table for Application Subnet
  - Name tag: osj-terraform-with-{aq | cp}-prv-ap-rt
  - VPC: osj-terraform-with-{aq | cp}-vpc

3. Private Route Table for Database Subnet
  - Name tag: osj-terraform-with-{aq | cp}-prv-db-rt
  - VPC: osj-terraform-with-{aq | cp}-vpc

Please include the resource definitions for all three route tables, and use the Name tag to label each route table accordingly.
```

<br/>

* AmazonQ
  - Route table 생성만이 아닌 Subnet 연결과 라우팅 작업까지 선제적으로 처리함
  - 요청한 이름과 다르게 생성 (ex. `prv` -> `private`)

* Copilot(GPT-4o)
  - 요청한 Route table만 생성

<br/>

👏 **생성 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-rt

![image](https://github.com/user-attachments/assets/f9ae39f1-5d59-4347-aab0-e636e0b7a255)

<br/>

### f. Routing Table에 Subnet 연결

* osj-terraform-with-{aq | cp}-pub-rt 서브넷 연결
  - osj-terraform-with-{aq | cp}-pub-a
  - osj-terraform-with-{aq | cp}-pub-c
* osj-terraform-with-{aq | cp}-prv-ap-rt 서브넷 연결
  - osj-terraform-with-{aq | cp}-prv-ap-a
  - osj-terraform-with-{aq | cp}-prv-ap-c
* osj-terraform-with-{aq | cp}-prv-db-rt 서브넷 연결
  - osj-terraform-with-{aq | cp}-prv-db-a
  - osj-terraform-with-{aq | cp}-prv-db-c

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/98c64f0f-32e6-4648-a0c5-e6aa126cf7ff)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to associate subnets with their respective AWS Route Tables.
 
* Associate the `osj-terraform-with-{aq | cp}-pub-rt` route table with the following subnets:
   - osj-terraform-with-{aq | cp}-pub-a
   - osj-terraform-with-{aq | cp}-pub-c

* Associate the `osj-terraform-with-{aq | cp}-prv-ap-rt` route table with the following subnets:
   - osj-terraform-with-{aq | cp}-prv-ap-a
   - osj-terraform-with-{aq | cp}-prv-ap-c

* Associate the `osj-terraform-with-{aq | cp}-prv-db-rt` route table with the following subnets:
   - osj-terraform-with-{aq | cp}-prv-db-a
   - osj-terraform-with-{aq | cp}-prv-db-c

 Use the `aws_route_table_association` resource for each association. If possible, make the code reusable by referencing variables from `variables.tf.`
```

* AmazonQ
  - 해당 스크립트의 구조와 자동적으로 하는 task에 대해 구체적으로 설명
  - route table associations 하는 여러 approach 제공

* Copilot(GPT-4o)
  - route table associatioin 리소스 6개 독립적으로 생성

<br/>

👏 **연결 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/assoc-subnets-to-rt

![image](https://github.com/user-attachments/assets/ae05b3d5-18bd-4f39-843c-1c91ed6b4bdc)

<br/>

### g. Routing Table에 라우팅 작업

* osj-terraform-with-{aq | cp}-pub-rt 라우팅 추가
  - 대상(CIDR): 0.0.0.0/0
  - 대상(위치): 인터넷 게이트웨이(osj-terraform-with-{aq | cp}-igw)
* osj-terraform-with-{aq | cp}-prv-ap-rt 라우팅 추가
  - 대상(CIDR): 0.0.0.0/0
  - 대상(위치): NAT 게이트웨이(osj-terraform-with-{aq | cp}-nat)
* osj-terraform-with-{aq | cp}-prv-db-rt 라우팅 필요 없음

<br/>

📌 **Console**
라우팅 테이블 우측 상단 작업 선택 > 라우팅 편집 > 라우팅 추가

![image](https://github.com/user-attachments/assets/38657c58-b7a4-4f11-a8fc-e7d6c8db381d)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to add routes to specific AWS Route Tables.

* For the route table osj-terraform-with-{aq | cp}-pub-rt, add a route:
  - Destination CIDR block: 0.0.0.0/0
  - Target: Internet Gateway (osj-terraform-with-{aq | cp}-igw)

* For the route table osj-terraform-with-{aq | cp}-prv-ap-rt, add a route:
  - Destination CIDR block: 0.0.0.0/0
  - Target: NAT Gateway (osj-terraform-with-{aq | cp}-nat)

* For the route table osj-terraform-with-{aq | cp}-prv-db-rt, no routing configuration is needed.

Use the `aws_route` resource in Terraform and consider using variables for dynamic referencing where appropriate.
```
<br/>

* AmazonQ
  - `aws_route`에서 지원하지 않는 dynamic 블록을 스크립트에 생성하여 에러 발생
  - configuration과 key features에 대한 설명이 구체적임

![image](https://github.com/user-attachments/assets/fb242c29-7844-4cea-be9f-07a956b00d13)

<br/>

* Copilot(GPT-4o)
  - 독립적인 `aws_route` 리소스 생성

<br/>

👏 **작업 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/add-routes-to-rt

![image](https://github.com/user-attachments/assets/07d727d3-d0cd-42b6-a093-8b78746d856d)
![image](https://github.com/user-attachments/assets/4014b2e9-abd6-46af-a7a1-2962525e8941)


<br/>

## 3-2. 웹 서버 구성
![image](https://github.com/user-attachments/assets/64767928-e501-466f-8f07-9676003f515c)

<br/>

### a. 웹 서버 생성
* 이름 : osj-terraform-with-{aq | cp}-app-1
* Amazon Machine Image(AMI) : Amazon Linux 2023 AMI
* 아키텍처 : 64비트(x86)
* 인스턴스 유형 : t2.micro
* 키 페어 : 새 키 페어 생성
    - 키 페어 이름 : osj-terraform-with-{aq | cp}-key
    - 키 페어 유형 : RSA
    - 프라이빗 키 파일 형식 : .pem
* 네트워크 설정
    - VPC : osj-terraform-with-{aq | cp}-vpc
    - 서브넷 : osj-terraform-with-{aq | cp}-prv-ap-{a|c}
    - 퍼블릭 IP 자동 할당 : 비활성화
    - 방화벽(보안 그룹) : 보안 그룹 생성
        - 보안 그룹 이름 : osj-terraform-with-{aq | cp}-ec2-sg
* 스토리지 구성 : 8GiB gp3
* 고급 세부 정보
   - 사용자 데이터: ../user_data.sh

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/98ed2f5c-1d4c-4470-a4ab-d4e7a15c8a4c)

<br/>

📌 **AI**
#### ▶ Try 1
* Prompt
```
Write Terraform scripts to create an AWS EC2 instance with the following configuration:
 * Name: osj-terraform-with-{aq | cp}-app-1
 * Amazon Machine Image (AMI): Amazon Linux 2023 AMI
 * Architecture: 64-bit (x86)
 * Instance Type: t2.micro
 * Key Pair
     - Create a new key pair
     - Key pair name: osj-terraform-with-{aq | cp}-key
     - Key type: RSA
     - Private key file format: .pem
 * Network Settings:
     - VPC: osj-terraform-with-{aq | cp}-vpc
     - Subnet: osj-terraform-with-{aq | cp}-prv-ap-{a|c}
     - Auto-assign public IP: disabled
 * Security Group:
     - Create a new security group
     - Security group name: osj-terraform-with-{aq | cp}-ec2-sg
 * Storage:
     - Root volume size: 8 GiB
     - Volume type: gp3
 * Advanced Settings:
     - Use the file ../user_data.sh as the user data script
 
Use Terraform resources such as aws_instance, aws_key_pair, aws_security_group, and necessary dependencies. Assume the VPC and subnet already exist.
```

<br/>

* AmazonQ
  - AMI Name만으로는 정보가 부족하여 AMI volume snapshot 크기와 지정한 볼륨 용량에 비해 커서 (30GB != 8GB) 에러 발생
  
* Copilot(GPT-4o)
  - AMI Name만으로는 정보가 부족하여 AMI volume snapshot 크기와 지정한 볼륨 용량에 비해 커서 (30GB != 8GB) 에러 발생
  - key pair 생성하는 법 안 알려주고 알아서 pub 파일 다운 받아 직접 path 등록하라고 함
  - 보안 그룹의 `ingress`, `egress` rule 자동 지정
  - 프롬프트 무시하고 vpc와 subnet 새로 생성해버림
  - security group name 누락

<br/>

#### ▶ Try 2
ec2 instance 2개 생성 요청으로 스크립트 변경

<br/>

* Prompt
```
How can I create two EC2 instances using Terraform where only the subnet and tag name are different?
```

* AmazonQ
  - `data` block과 `local` block 사용하여 스크립트 제시
* Copilot(GPT-4o)
  - `count` 변수 활용, `variable`에 subnet id 직접 작성하여 인덱스 접근 방식으로 스크립트 제시

<br/>

👏 **작업 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-ec2

![image](https://github.com/user-attachments/assets/293378c6-4d95-4227-aa13-f4fafa969948)

<br/>

### a+. Security Group 인바운드 규칙 수정
* 보안 그룹: osj-terraform-with-{aq | cp}-ec2-sg
* 인바운드 규칙
  - 규칙 1
    - 유형: 사용자 지정 TCP
    - 프로토콜: TCP
    - 포트 범위: 80
    - 소스: 100.0.0.0/24
    - 설명: osj-terraform-with-{aq | cp}-pub-a-CIDR
  - 규칙 2
    - 유형: 사용자 지정 TCP
    - 프로토콜: TCP
    - 포트 범위: 80
    - 소스: 100.0.10.0/24
    - 설명: osj-terraform-with-{aq | cp}-pub-c-CIDR

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/267282f6-b7c9-4f61-ad6a-64ddf6dcd6d1)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Generate a Terraform script to modify the inbound rules of a Security Group.

* Security Group Name: osj-terraform-with-{aq | cp}-ec2-sg
* Inbound Rules:
  * Rule 1:
    - Type: Custom TCP
    - Protocol: TCP
    - Port Range: 80
    - Source: 100.0.0.0/24
    - Description: osj-terraform-with-{aq | cp}-pub-a-CIDR
  * Rule 2:
    - Type: Custom TCP
    - Protocol: TCP
    - Port Range: 80
    - Source: 100.0.10.0/24
    - Description: osj-terraform-with-{aq | cp}-pub-c-CIDR
```

<br/>

* AmazonQ
  - security group rule 리소스를 하나씩 생성하는 방안과 local 블록을 통해 더 유지관리하기 쉬운 방안 두 가지 제안
* Copilot(GPT-4o)
  - security group 리소스 내부 ingress block 하나씩 생성

<br/>

👏 **작업 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/modify-sg-rules

![image](https://github.com/user-attachments/assets/d90a47cf-d81d-496e-be83-efe15703ea75)


<br/>


### b. Target Group 생성
* 대상 유형 선택: 인스턴스
* 대상 그룹 이름: osj-terraform-with-{aq | cp}-target-group
* 프로토콜, 포트: HTTP:80
* VPC: osj-terraform-with-{aq | cp}-vpc
* EC2 연결: 아래에 보류 중인 것으로 포함
  - osj-terraform-with-{aq | cp}-app-1
  - osj-terraform-with-{aq | cp}-app-2


📌 **Console**
![image](https://github.com/user-attachments/assets/36955963-b015-402f-ac56-c9ba12d5ab95)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to create an AWS Target Group with the following configuration:
* Target type: instance
* Target group name: osj-terraform-with-{aq | cp}-target-group
* Protocol and port: HTTP:80
* VPC: osj-terraform-with-{aq | cp}-vpc
* Register the following EC2 instances as targets (assumed to be created beforehand and their instance IDs available):
  - osj-terraform-with-{aq | cp}-app-1
  - osj-terraform-with-{aq | cp}-app-2
```

<br/>

* 사전에 이름 글자 제한 막아주지 못해서 생기는 에러
![image](https://github.com/user-attachments/assets/811ac7da-1bfe-44f2-b42b-37dbe61bee3b)

* AmazonQ
  - 처음 답변이 기존 코드를 참조하지 않는 듯하여 '@File > amazonQ/main.tf` 파일 추가해서 질의하니 답변 괜찮음
* Copilot(GPT-4o)
  - `aws_instance` id 직접 `variables.tf`에 입력하라는 점이 맘에 안 들어서 재질의 후 답변 얻음

<br/>


👏 **작업 성공**
- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-target-group

![image](https://github.com/user-attachments/assets/5ffffe23-d359-433b-839b-c261383b67ad)

<br/>

### c. Load Balancer 생성
* Security Group 생성
  * 보안 그룹 이름: osj-terraform-with-{aq | cp}-alb-sg
  * 설명: security group for load balancer
  * VPC: osj-terraform-with-{aq | cp}-vpc
  * 인바운드 규칙
    - 규칙 1
      - 유형: 사용자 지정 TCP
      - 프로토콜: TCP
      - 포트 범위: 80
      - 소스: 0.0.0.0/0
  * 아웃바운드 규칙
    - 규칙 1
      - 유형: 모든 트래픽
      - 프로토콜: 전체
      - 포트 범위: 전체
      - 소스: 0.0.0.0/0
* Load Balancer 생성
  * 로드 밸런서 이름: osj-terraform-with-{aq | cp}-alb
  * 체계: 인터넷 경계
  * IP 주소 유형: IPv4
  * 네트워크 매핑
    - VPC: osj-terraform-with-{aq | cp}-vpc
    - 매핑
      - ap-northeast-2a: osj-terraform-with-{aq | cp}-pub-a
      - ap-northeast-2c: osj-terraform-with-{aq | cp}-pub-c
  * 보안 그룹: osj-terraform-with-{aq | cp}-alb-sg
  * 리스너 및 라우팅
    - 프로토콜: HTTP
    - 포트: 80
    - 기본 작업: osj-terraform-with-{aq | cp}-tg

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/25ae92d8-fc05-4ac0-8a46-16d1c336fea1)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script that creates an AWS Security Group and an Application Load Balancer with the following configuration:

* Security Group Configuration:
  * Name: osj-terraform-with-{aq | cp}-alb-sg
  * Description: "security group for load balancer"
  * VPC: osj-terraform-with-{aq | cp}-vpc
  * Inbound Rule:
    - Type: Custom TCP
    - Protocol: TCP
    - Port Range: 80
    - Source: 0.0.0.0/0
  * Outbound Rule:
    - Type: All Traffic
    - Protocol: All
    - Port Range: All
    - Destination: 0.0.0.0/0

* Application Load Balancer Configuration:
  * Name: osj-terraform-with-{aq | cp}-alb
  * Scheme: internet-facing
  * IP address type: IPv4
  * VPC: osj-terraform-with-{aq | cp}-vpc
  * Subnet mappings:
    - ap-northeast-2a: osj-terraform-with-{aq | cp}-pub-a
    - ap-northeast-2c: osj-terraform-with-{aq | cp}-pub-c
  * Security Group: osj-terraform-with-{aq | cp}-alb-sg
  * Listener:
    - Protocol: HTTP
    - Port: 80
    - Default action: forward to target group osj-terraform-with-{aq | cp}-tg
```

* AmazonQ
  - local block 사용 x
  
* Copilot(GPT-4o)
  - 요청대로 잘 생성


<br/>

👏 **작업 성공**

- 최종 스크립트 확인: https://github.com/skcc-sojung/terraform-with-ai/tree/create-alb

![image](https://github.com/user-attachments/assets/44e5e5cb-ec0d-4fb0-98bc-31f0a1fe9a90)


<br/>

### 👏 최종 웹 서버 접속 테스트

* AWS Console
![image](https://github.com/user-attachments/assets/9c0c0859-5452-41d0-a64c-689d9bfe0168)

<br/>

* amazonQ
![image](https://github.com/user-attachments/assets/843a3d05-efac-4c4e-b66b-f4410e71a837)

<br/>

* Copilot(GPT-4o)
![image](https://github.com/user-attachments/assets/4a5af223-4018-415d-aee9-ecd2283fc85e)



<br/>
<br/>

## 3-3. 데이터베이스 구성
![image](https://github.com/user-attachments/assets/f9101f75-608d-43fe-9210-3e73c65fce3a)

<br/>

### a. 서브넷 그룹 생성
* 이름: osj-terraform-with-{aq | cp}-db-sbg
* 설명: subnet group for osj-terraform-with-{aq | cp} db
* VPC: osj-terraform-with-{aq | cp}-vpc
* 서브넷 추가
  - 가용 영역: ap-northeast-2a, ap-northeast-2c
  - 서브넷: osj-terraform-with-{aq | cp}-prv-db-a (100.0.40.0/24), osj-terraform-with-{aq | cp}-prv-db-c (100.0.50.0/24)

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/b8a2cd39-4c2a-4f20-8af4-83387981ee51)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to create an Amazon RDS DB subnet group with the following configuration:
* Name: osj-terraform-with-{aq | cp}-db-sbg
* Description: subnet group for osj-terraform-with-{aq | cp} db
* VPC: osj-terraform-with-{aq | cp}-vpc
* Subnets:
  - Availability Zone ap-northeast-2a: Subnet osj-terraform-with-{aq | cp}-prv-db-a (CIDR: 100.0.40.0/24)
  - Availability Zone ap-northeast-2c: Subnet osj-terraform-with-{aq | cp}-prv-db-c (CIDR: 100.0.50.0/24)
```
* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인:

<br/>

### b. RDS 생성
* 데이터베이스 생성 방식 선택: 표준 생성
* 엔진 옵션: MySQL
* 엔진 버전: MySQL 8.0.34
* 템플릿: 개발/테스트
* 가용성 및 내구성: 다중 AZ DB 인스턴스
* DB 인스턴스 식별자: osj-terraform-with-{aq | cp}-rds
* 자격 증명 설정
  - 마스터 사용자 이름: dbadmin
  - 마스터 암호: dbadmin1234
* 인스턴스 구성
  - DB 인스턴스 클래스: 버스터블 클래스
  - DB spec: db.t3.small
* 스토리지
  - 스토리지 유형: 프로비저닝된 IOPS SSD(io1)
  - 할당된 스토리지: 100GiB
  - 프로비저닝된 IOPS: 3000
* 연결
  - 컴퓨팅 리소스: EC2 컴퓨팅 리소스에 연결 안 함
  - 네트워크 유형: IPv4
  - VPC: osj-terraform-with-{aq | cp}-vpc
  - DB 서브넷 그룹: osj-terraform-with-{aq | cp}-subnet-group
  - 퍼블릭 액세스: 아니요
  - VPC 보안 그룹: 새로 생성
    - 새 VPC 보안 그룹 이름: osj-terraform-with-{aq | cp}-rds-sg
* 모니터링
  - Enhanced 모니터링 활성화 false
* 추가 구성
  - 백업: 자동 백업 활성화 false

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/16e1cc0b-57f2-45f2-a88d-038dc53100cf)


<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to create an Amazon RDS instance along with a new VPC security group. Use the following configuration:

#### General Settings
- **Creation method**: Standard Create  
- **Engine**: MySQL  
- **Engine version**: 8.0.34  
- **Template**: Dev/Test  
- **Multi-AZ deployment**: Enabled  
- **DB instance identifier**: `osj-terraform-with-{aq | cp}-rds`  

#### Credentials
- Master username: `dbadmin`  
- Master password: `dbadmin1234`  

#### Instance Configuration
- DB instance class: Burstable class  
- DB instance type: `db.t3.small`  

#### Storage
- Storage type: Provisioned IOPS SSD (`io1`)  
- Allocated storage: `100GiB`  
- Provisioned IOPS: `3000`  

#### Connectivity
- VPC: `osj-terraform-with-{aq | cp}-vpc`  
- Subnet group: `osj-terraform-with-{aq | cp}-subnet-group`  
- Public access: No  
- Network type: IPv4  
- Do not connect to EC2 compute resources  
- Create a new VPC Security Group:  
  - Name: `osj-terraform-with-{aq | cp}-rds-sg`  

#### Monitoring
- Enhanced Monitoring: Disabled  

#### Additional Configuration
- Automatic backups: Disabled

```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인: 

<br/>

### c. 웹 서버와 데이터베이스 연결
* 웹 서버 보안그룹(osj-terraform-with-{aq | cp}-ec2-sg) 인바운드 규칙 추가
  - 인바운드 규칙 1
    - 프로토콜: TCP
    - 포트: 3306
    - IP: 100.0.40.0/24
    - 설명: DB Subnet #1
  - 인바운드 규칙 2
    - 프로토콜: TCP
    - 포트: 3306
    - IP: 100.0.50.0/24
    - 설명: DB Subnet #2

* DB 보안 그룹(osj-terraform-with-{aq | cp}-rds-sg) 인바운드 규칙 추가
  - 인바운드 규칙 1
    - 프로토콜: TCP
    - 포트: 3306
    - IP: osj-terraform-with-{aq | cp}-app-1의 IP 주소
    - 설명: Web Server #1
  - 인바운드 규칙 2
    - 프로토콜: TCP
    - 포트: 3306
    - IP: osj-terraform-with-{aq | cp}-app-2의 IP 주소
    - 설명: Web Server #2

📌 **Console**
![image](https://github.com/user-attachments/assets/c42b7a27-6b72-4480-937d-1850711f14a1)
![image](https://github.com/user-attachments/assets/198e110c-f504-475a-ab42-01d1b68292c7)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to connect a web server to a database by configuring security group inbound rules.

#### Web Server Security Group
- Security Group Name: `osj-terraform-with-{aq | cp}-ec2-sg`
- Add the following inbound rules:
  - **Rule 1**
    - Protocol: TCP  
    - Port: 3306  
    - Source IP: `100.0.40.0/24`  
    - Description: `DB Subnet #1`
  - **Rule 2**
    - Protocol: TCP  
    - Port: 3306  
    - Source IP: `100.0.50.0/24`  
    - Description: `DB Subnet #2`

#### Database Security Group
- Security Group Name: `osj-terraform-with-{aq | cp}-rds-sg`
- Add the following inbound rules:
  - **Rule 1**
    - Protocol: TCP  
    - Port: 3306  
    - Source IP: Public IP address of `osj-terraform-with-{aq | cp}-app-1`  
    - Description: `Web Server #1`
  - **Rule 2**
    - Protocol: TCP  
    - Port: 3306  
    - Source IP: Public IP address of `osj-terraform-with-{aq | cp}-app-2`  
    - Description: `Web Server #2`
```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인: 

<br/>

### d. 통신 테스트
* IAM 역할 생성
  - 신뢰할 수 있는 엔티티 유형: AWS 서비스
  - 사용 사례: EC2
  - 권한: AmazonSSMFullAccess
  - 역할 이름: osj-terraform-with-{aq | cp}-ec2-role

* EC2에 IAM 역할 업데이트
  - EC2: osj-terraform-with-{aq | cp}-app-1
  - IAM 역할: osj-terraform-with-{aq | cp}-ec2-role


📌 **Console**
📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script to:
1. Create an IAM role for EC2 to test database communication.
2. Attach the IAM role to an existing EC2 instance.

#### Part 1: Create IAM Role
- IAM Role Name: `osj-terraform-with-{aq | cp}-ec2-role`
- Trusted Entity Type: AWS service
- Use Case: EC2
- Permissions Policy: `AmazonSSMFullAccess`

#### Part 2: Attach IAM Role to EC2
- EC2 Instance Name: `osj-terraform-with-{aq | cp}-app-1`
- IAM Role to Attach: `osj-terraform-with-{aq | cp}-ec2-role`
```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인:

<br/>
<br/>

## 3-4. 백업/모니터링 및 보안 구성
![image](https://github.com/user-attachments/assets/923695d7-d512-4e18-9b7c-14759d1ba339)

<br/>

### a. 백업 구성
* 백업 볼트 생성
  * 웹 서버 백업 볼트
    - 백업 볼트 이름: osj-terraform-with-{aq | cp}-ec2-backup-vault
    - 암호화 키: aws/backup
  * 데이터베이스 백업 볼트
    - 백업 볼트 이름: osj-terraform-with-{aq | cp}-rds-backup-vault
    - 암호화 키: aws/backup

* 백업 계획 생성
  * 웹 서버 백업 계획
    - 백업 계획 옵션: 새 계획 수립
    - 백업 계획 이름: osj-terraform-with-{aq | cp}-ec2-backup-plan
    - 백업 규칙 이름: osj-terraform-with-{aq | cp}-ec2-backup-rule
    - 백업 볼트: osj-terraform-with-{aq | cp}-ec2-backup-vault
    - 백업 빈도: 매일
    - 백업 기간
      - 시작 시간: 0시 (Asia/Seoul)
      - 내에서 시작: 8시간
      - 다음 시간 내에 완료: 7일
    - 콜드 스토리지로 전환: false
    - 보존 기간: 14일
    - 리소스 할당 이름: osj-terraform-with-{aq | cp}-ec2-resource-assign
    - IAM 역할: 기본 역할
    - 리소스 선택
      - 리소스 선택 정의: 특정 리소스 유형 포함
      - 특정 리소스 유형 선택: EC2
      - 인스턴스 ID: osj-terraform-with-{aq | cp}-app-1, osj-terraform-with-{aq | cp}-app-2
  * DB 백업 계획
    - 백업 계획 옵션: 새 계획 수립
    - 백업 계획 이름: osj-terraform-with-{aq | cp}-rds-backup-plan
    - 백업 규칙 이름: osj-terraform-with-{aq | cp}-rds-backup-rule
    - 백업 볼트: osj-terraform-with-{aq | cp}-rds-backup-vault
    - 백업 빈도: 매일
    - 백업 기간
      - 시작 시간: 0시 (Asia/Seoul)
      - 내에서 시작: 8시간
      - 다음 시간 내에 완료: 7일
    - 콜드 스토리지로 전환: false
    - 보존 기간: 14일
    - 리소스 할당 이름: osj-terraform-with-{aq | cp}-rds-resource-assign
    - IAM 역할: 기본 역할
    - 리소스 선택
      - 리소스 선택 정의: 특정 리소스 유형 포함
      - 특정 리소스 유형 선택: RDS
      - 인스턴스 ID: osj-terraform-with-{aq | cp}-rds

<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/8e1eebad-39ad-4fdc-8999-19c87024c7b9)
![image](https://github.com/user-attachments/assets/a1311186-36e2-4052-8fc6-8a8dc02b8bd9)


<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script that does the following:

---

### 1. Create Backup Vaults

#### Web Server Backup Vault
- Backup vault name: `osj-terraform-with-{aq | cp}-ec2-backup-vault`
- Encryption key: `aws/backup`

#### Database Backup Vault
- Backup vault name: `osj-terraform-with-{aq | cp}-rds-backup-vault`
- Encryption key: `aws/backup`

---

### 2. Create Backup Plans

#### Web Server Backup Plan
- Plan type: Create a new backup plan
- Backup plan name: `osj-terraform-with-{aq | cp}-ec2-backup-plan`
- Backup rule name: `osj-terraform-with-{aq | cp}-ec2-backup-rule`
- Backup vault: `osj-terraform-with-{aq | cp}-ec2-backup-vault`
- Backup frequency: Daily
- Backup window:
  - Start time: 00:00 (Asia/Seoul time zone)
  - Start within: 8 hours
  - Complete within: 7 days
- Transition to cold storage: false
- Retention period: 14 days
- Resource assignment name: `osj-terraform-with-{aq | cp}-ec2-resource-assign`
- IAM role: Default AWS Backup role
- Resource selection:
  - Type: Include specific resource types
  - Resource type: EC2
  - Instance IDs: `osj-terraform-with-{aq | cp}-app-1`, `osj-terraform-with-{aq | cp}-app-2`

#### Database Backup Plan
- Plan type: Create a new backup plan
- Backup plan name: `osj-terraform-with-{aq | cp}-rds-backup-plan`
- Backup rule name: `osj-terraform-with-{aq | cp}-rds-backup-rule`
- Backup vault: `osj-terraform-with-{aq | cp}-rds-backup-vault`
- Backup frequency: Daily
- Backup window:
  - Start time: 00:00 (Asia/Seoul time zone)
  - Start within: 8 hours
  - Complete within: 7 days
- Transition to cold storage: false
- Retention period: 14 days
- Resource assignment name: `osj-terraform-with-{aq | cp}-rds-resource-assign`
- IAM role: Default AWS Backup role
- Resource selection:
  - Type: Include specific resource types
  - Resource type: RDS
  - Instance ID: `osj-terraform-with-{aq | cp}-rds`
```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인:

<br/>

### b. CloudTrail 구성
* CloudTrail 추적 생성
  - 추적 이름: osj-terraform-with-{aq | cp}-cloudtrail
  - 스토리지 위치: 새 S3 버킷 생성
  - 추적 로그 버킷 및 폴더: osj-terraform-with-{aq | cp}-cloudtrail-logs
  - AWS KMS 별칭: osj-terraform-with-{aq | cp}-cloudtrail-kms
  - 이벤트 유형: 관리 이벤트
  - API 활동: 읽기, 쓰기

📌 **Console**
![image](https://github.com/user-attachments/assets/14bb1281-c8d2-4d86-a7fe-f2c0a340047f)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Write a Terraform script that creates an AWS CloudTrail configuration with the following settings:

---

### 1. CloudTrail Trail
- Trail name: `osj-terraform-with-{aq | cp}-cloudtrail`
- Storage location: Create a new S3 bucket
- S3 bucket and folder for CloudTrail logs: `osj-terraform-with-{aq | cp}-cloudtrail-logs`
- AWS KMS key alias for log encryption: `osj-terraform-with-{aq | cp}-cloudtrail-kms`
- Event type: Management events only
- API activity to log: Read and Write operations

```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인:

<br/>

### c. 네트워크 모니터링 구성
* CloudWatch 로그 그룹 생성
  - 로그 그룹 이름: osj-terraform-with-{aq | cp}-vpc-log-groups
  - 보존 설정: 1주(7일)
* IAM 정책 생성
  - 정책 편집기: JSON
  - 코드
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams"
            ],
            "Resource": "*"
        }
    ]
}
```

* IAM 역할 생성
  - 역할 이름: osj-terraform-with-{aq | cp}-vpc-flow-log-rule
  - 신뢰할 수 있는 엔티티 유형: 사용자 지정 신뢰 정책
  - 사용자 지정 신뢰 정책 json
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "vpc-flow-logs.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

* VPC(osj-terraform-with-{aq | cp}-vpc) 플로우 로그 생성
  - 이름: osj-terraform-with-{aq | cp}-vpc-flow-logs
  - 필터: 모두
  - 대상: CloudWatch Logs로 전송
  - 대상 로그 그룹: osj-terraform-with-{aq | cp}-vpc-log-groups
  - IAM 역할: osj-terraform-with-{aq | cp}-vpc-flow-log-role
  - 로그 레코드 형식: AWS 기본 형식


<br/>

📌 **Console**
![image](https://github.com/user-attachments/assets/f784f777-ffe1-4684-8d5d-567daec71a6e)
![image](https://github.com/user-attachments/assets/e6625b0e-8d9c-4f07-a280-badd65fc040d)
![image](https://github.com/user-attachments/assets/14de9950-5bbc-40e1-a1eb-68c0746ea849)



📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Create a Terraform script to configure network monitoring on AWS.

- **Create a CloudWatch Log Group**
  - Log Group Name: osj-terraform-with-{aq | cp}-vpc-log-groups
  - Retention Settings: 1 week (7 days)

- **Create an IAM Policy**
  - Policy Editor: JSON
  - Code: json

- **Create an IAM Role**
  - Role Name: osj-terraform-with-{aq | cp}-vpc-flow-log-rule
  - Trusted Entity Type: Custom Trust Policy
  - Custom Trust Policy: json

- **Create VPC Flow Logs for VPC (osj-terraform-with-{aq | cp}-vpc)**
  - Name: osj-terraform-with-{aq | cp}-vpc-flow-logs
  - Filter: All
  - Destination: Send to CloudWatch Logs
  - Target Log Group: osj-terraform-with-{aq | cp}-vpc-log-groups
  - IAM Role: osj-terraform-with-{aq | cp}-vpc-flow-log-role
  - Log Record Format: AWS default format
```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인:

<br/>

### d. WAF 구성
* WAF > Web ACL 생성
  - WEB ACL details
    - Name: osj-terraform-with-{aq | cp}-waf
    - CloudWatch metric name: osj-terraform-with-{aq | cp}-waf
    - Resource type: Regional resources
    - Region: Asia Pacific (Seoul)
  - Add Associated AWS resources
    - Resource type: Application Load Balancer(osj-terraform-with-{aq | cp}-alb)
  - Add Rules
    - Add managed rule groups
    - AWS managed rule groups -> Core rule set
  - Default action: Allow


📌 **Console**
![image](https://github.com/user-attachments/assets/6ffb9da5-1025-482e-acae-9f9a603a8000)

<br/>

📌 **AI**
#### ▶ Try 1

* 프롬프트
```
Create a Terraform script to configure a Web ACL for AWS WAF.

- **Create a Web ACL**
  - Web ACL Details:
    - Name: osj-terraform-with-{aq | cp}-waf
    - CloudWatch Metric Name: osj-terraform-with-{aq | cp}-waf
    - Resource Type: Regional resources
    - Region: Asia Pacific (Seoul)

- **Add Associated AWS Resources**
  - Resource Type: Application Load Balancer (osj-terraform-with-{aq | cp}-alb)

- **Add Rules**
  - Add Managed Rule Groups:
    - AWS Managed Rule Groups -> Core Rule Set

- **Default Action: Allow**
```

* AmazonQ
* Copilot(GPT-4o)

<br/>

👏 **작업 성공**

- 최종 스크립트 확인:

<br/>
<br/>

***

# 4. Copilot(GPT-4o) vs Amazon Q Dev. 비교 분석

## 4-1. 개요

위에서 AI에게 요청한 테라폼 스크립트를 크게 4개의 카테고리에 대한 요청으로 분류하여 평가합니다.

* 독립적인 자원 생성에 대한 스크립트 요청: 단일 리소스를 새롭게 정의하고 생성하는 요청
  - VPC 생성 요청
  - Subnet 생성 요청
  - IGW 생성 요청
  - NAT Gateway 생성 요청
  - Routing Table 생성 요청
  - Target Group 생성

* 독립적인 자원의 특화된 기능을 활성화하는 스크립트 요청: 이미 생성된 자원의 세부 기능이나 속성을 활성화하는 목적의 요청
  - EC2 생성(퍼블릭 IP 자동 할당 : 비활성화)
  - Load Balancer 생성(Inbound Rule, Outbound Rule 함께 배포 | 체계: 인터넷 경계 | 네트워크 매핑..)

* 이미 생성된 자원을 수정하는 스크립트 요청: 기존 리소스에 설정 변경이나 속성 추가 등을 요청하는 경우
  - Routing Table에 Subnet 연결
  - Routing Table에 라우팅 작업
  - Security Group 인바운드 규칙 수정(다수의 Inbound Rule 함께 배포)

* 여러 개의 묶음 자원을 생성하는 스크립트 요청: 서로 연결된 여러 리소스를 함께 구성하는 시나리오를 요청하는 경우
  - EC2 생성(EC2 + Security Group + Key pair)
  - Load Balancer 생성(ALB + Security Group)

각 카테고리마다 생산성, 편의성, 정확성 측면에서 Console, Copilot(GPT-4o), Amazon Q Dev.를 표 형태로 비교 분석합니다.

| 항목 | GitHub Copilot (GPT-4o) | Amazon Q Developer |
|------|--------------------------|---------------------|
| **1. 생산성** | 다양한 클라우드 벤더와 멀티플랫폼 지원. 자연어 기반 Terraform 생성이 가능하며, 반복 작성 속도가 우수함. | AWS 콘솔, Cloud9, JetBrains 등과 깊은 통합으로 AWS 환경에서 빠른 코드 작성 가능. 생성 속도는 GPT-4o 대비 최대 97% 빠름 ([출처](https://aws.amazon.com/blogs/machine-learning/benchmarking-amazon-nova-and-gpt-4o-models-with-flotorch)) |
| **2. 정확성** | 복잡한 인프라 구성에서도 상대적으로 정확도 높음. AWS 외 구성에서도 안정적인 코드 생성 | AWS 리소스 관련 프롬프트에서 높은 정확도 보이며, 공식 문서 기반 응답이 많음 |
| **3. 재현성** | 동일한 프롬프트 입력 시 결과 일관성이 높음 | AWS 리소스 프롬프트에서는 동일 결과 재현성이 뛰어남 |
| **4. 학습 곡선** | 일반 개발자 대상. 다양한 언어/툴과 자연스럽게 통합되어 접근이 쉬움 | AWS에 익숙한 개발자에게 직관적이며, 리소스 명세 중심으로 사용법이 빠르게 습득됨 |
| **5. IDE 통합성** | VS Code, JetBrains 등 주요 IDE 지원. GitHub 기반의 프로젝트에 적합 | Cloud9, JetBrains 등 AWS 중심 IDE에 최적화 |
| **6. 프롬프트 작성 난이도** | 명령형 자연어로 간단하게 입력 가능. 특정 리소스 명이나 구성 방식 제시 시 성능 향상 | AWS 리소스 명세와 구조화된 문장을 통해 높은 응답 품질 확보 가능 |

<br/>

<br/>

| 항목 | Amazon Q | GitHub Copilot (GPT-4o) |
|------|----------|--------------------------|
| **파일 구조** | `main.tf`, `variables.tf`, `outputs.tf`로 명확하게 분리 | 대부분 `main.tf` 하나로 통합 |
| **설명 및 문맥 이해** | 스크립트 흐름 및 목적 설명이 자세하고 단계별 가이드를 제공 | 대부분 설명 없이 코드만 제시 |
| **요구 사항 반영** | 기존 코드 컨텍스트 반영 및 자동 분석 (예: VPC 참조) | 요청한 정보만 반영, 문맥 이해 부족 |
| **자동화 수준** | 선제적 구성 (라우팅, 연결 작업 등 자동 처리) | 사용자 요청에 충실하되 수동 구성 유도 |
| **유연성** | `data`, `local`, 변수 활용 등 파라미터화 강조 | 인덱스 접근 방식, 간단한 변수 처리에 치중 |
| **에러 발생률** | 자동화 중 일부 누락/오류 발생 가능성 존재 | 정확하나 deprecated argument 사용 경향 |
| **리소스 네이밍** | 구체적이고 명확 (예: `public_subnet_2a`) | 단순한 이름 사용 (예: `subnet1`) |
| **보안 그룹 처리** | 다양한 구성 방식 제안 (`local`, 리소스별 등) | 단일한 접근만 제시 (`ingress` 하나씩) |
| **AMI/인프라 세부 처리** | AMI 용량과 볼륨 크기 mismatch 오류 발생 | 동일한 문제 있음, key pair 처리 불친절 |
| **로드밸런서 및 타깃 그룹 생성** | 기존 파일을 참조해 생성, context-aware | 초기엔 직접 변수 입력 유도, 후속 질의 필요 |

<br/>



<br/>


:white_check_mark: 독립적인 자원 생성에 대한 스크립트 요청

|    | Console | Copilot(GPT-4o) | Amazon Q Dev.
|:----------|:----------:|----------:|----------:|
| 생산성 |   |   |  
| 편의성 |   |   |  
| 정확성 |   |   |  

<br/>

:white_check_mark: 독립적인 자원의 특화된 기능을 활성화하는 스크립트 요청

* Security Group 다수의 Rule 함께 배포
    * port 443(https), 22(ssh) → 특정 ip open
* S3 객체 잠금 활성화 상태 생성
    * deafult 값 수정
* public IP 활성화 → ENI 붙게

|    | Console | Copilot(GPT-4o) | Amazon Q Dev.
|:----------|:----------:|----------:|----------:|
| 생산성 |   |   |  
| 편의성 |   |   |  
| 정확성 |   |   |  

<br/>

:white_check_mark: 이미 생성된 자원을 수정하는 스크립트 요청

* 테라폼: console 아닌 코드만 봐도 우리 자원 상태 확인
* EC2 인스턴스 타입 변경
    * EC2 생성부터 테라폼 사용 case
    * EC2 생성 console 사용 case

|    | Console | Copilot(GPT-4o) | Amazon Q Dev.
|:----------|:----------:|----------:|----------:|
| 생산성 |   |   |  
| 편의성 |   |   |  
| 정확성 |   |   |  

<br/>

:white_check_mark: 여러 개의 묶음 자원을 생성하는 스크립트 요청

* 묶음 자원에 대한 코드 생성
    * 2-Tier (LB + EC2)
    * 3-Tier (LB + EC2 + RDS)
* 네트워크 자원, Security Group, NAT Gateway, IGW → 이미 생성된 리소스 
* 아키텍처 이미지 인풋 - Copilot



<br/>

✍️ 개인적으로 느낀 점
Terraform 스크립트를 작성하면서 Amazon Q와 **Copilot (GPT-4o)**를 번갈아가며 사용해봤는데, 두 도구는 지향점 자체가 다르다는 걸 강하게 느꼈어요.

Amazon Q는 마치 “경험 많은 AWS Solutions Architect”처럼 전체적인 구조, 파일 분리, 변수 설계까지 꼼꼼히 챙겨줍니다. 한편으로는 “내가 이걸 시켰나?” 싶은 코드까지 먼저 제안해버려서, 간혹 원치 않는 리소스를 포함하거나 오류를 일으킬 때도 있었어요. 예를 들어 map_public_ip_on_launch = true를 자동으로 넣는다든지, aws_route에서 dynamic 블록을 생성해서 실제로는 Terraform에서 안 되는 구문을 쓰는 경우도 있었죠.

Copilot은 더 “성실한 코딩 비서”에 가까웠어요. 프롬프트를 주면 말한 것만 딱 해줍니다. 변수나 local, data 블록 활용은 덜하지만, 정직하게 내가 요청한 리소스만 깔끔하게 생성해줘서 디버깅하기엔 더 편했어요. 대신, 보안 그룹을 만들면서 name을 생략하거나, EC2에서 필요한 Key Pair는 스스로 만들지 않고 “알아서 하세요” 식으로 넘겨버리는 건 아쉬웠습니다.

Amazon Q는 인프라를 처음 설계하거나, 구조적으로 배우고 싶을 때 굉장히 유용합니다. "왜 이렇게 구성했는지", "이 옵션은 왜 필요한지" 등을 상세하게 알려줘서 Terraform 학습에 정말 큰 도움이 돼요.
Copilot은 이미 설계된 구조 내에서 빠르게 리소스를 추가하거나 실험적으로 코드 짜볼 때 좋습니다. 요청한 바를 정확하게 수행하면서도 불필요한 추론은 하지 않거든요.

## 4-4. 사용 소감 (개인적 체험 기반)
두 도구를 Terraform 환경에서 직접 사용하면서 아래와 같은 차이를 체감하였다. 객관적인 수치를 넘어선 사용자 경험(User Experience) 측면을 기술한다.

* Copilot (GPT-4o)
다양한 상황에서 창의적인 코드 제안을 받을 수 있으며, AWS 외의 멀티클라우드 구성에도 유연하게 대응 가능했다. 특히 반복 작성이 많은 패턴에서는 뛰어난 자동 완성 능력을 보여줬다.
다만, 복잡한 리소스 간 의존성이나 특정 AWS 리소스 속성에 대해 일부 누락되는 경우가 있어, 결과물 확인과 수정을 위한 Terraform 지식이 어느 정도 필요했다.

* Amazon Q Developer
AWS 리소스에 대한 이해도가 매우 높으며, 콘솔과의 통합으로 실제 사용 예제를 기반으로 한 코드 생성이 강점이었다. 실질적인 배포 가능한 코드를 빠르게 확보할 수 있었으며, 리소스 명세 기반 생성이 익숙할 경우 매우 빠른 결과를 얻을 수 있다.
다만, 자연어 해석 능력은 GPT-4o 대비 다소 제한적으로 느껴졌으며, AWS 외 환경이나 복잡한 커스텀 구성을 요청하는 경우는 Copilot보다 제약이 있었다.

요약:
- Copilot: 유연하고 창의적인 코드 보조 도구. Terraform 경험자가 사용 시 강력한 생산성 제공.
- Amazon Q: 정확하고 실용적인 AWS 중심 코드 생성. 빠른 배포와 오류 없는 실행에 유리.

<br/>

***

# 5. 결론 및 제언

| 항목 | Amazon Q | GitHub Copilot (GPT-4o) |
|------|----------|--------------------------|
| **컨텍스트 인식** | 이전 코드 기반으로 정확하게 파악하고 필요한 참조 생성 | 항상 처음부터 작성, context 인식 약함 |
| **개발 흐름 지원** | 모듈화된 작업 제안 및 설명이 잘 되어 있어 학습에도 유리 | 직접 작업 흐름 구상 필요 |
| **문서화 및 가이드** | 각 리소스의 역할과 구성 방식에 대한 설명이 구체적 | 별도 설명 없이 코드만 제공 |
| **사용 편의성** | 처음에는 다소 장황하게 느껴질 수 있으나 정합성 높음 | 빠르고 직관적이나 유지보수 측면에선 아쉬움 |
| **창의적 제안** | 다양한 리소스 구성 방법 제시 (`local`, `for_each`) | 보편적이고 정형화된 방식에 집중 |
| **실제 코드 품질** | 자동화된 구성에 따른 의도치 않은 오류 가능성 있음 | 코드 자체는 단순하지만 안정적임 |

<br/>

* 도입 시 기대효과
* 향후 연구 및 추가 검토 필요 사항
    * CSP: Azure에 대한 테스트 필요
    * 다른 AI 툴
    * 다른 IDE
    * 시나리오에서 다루지 않은 리소스에 대한 테스트

