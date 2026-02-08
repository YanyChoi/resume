# **최용환 - Yany Choi**
☎️ (+82) 10-9465-9818 | 📫 yhc000818@gmail.com | [Github](https://github.com/YanyChoi) | [Linkedin](https://linkedin.com/in/yany-choi)

## **Summary**
- 클라우드 네이티브 환경에서의 인프라 설계 및 운영에 전문성을 보유한 SRE
- AWS, Kubernetes 기반 시스템의 안정성 향상과 비용 최적화에 강점
- 한국어/영어 원어민 수준 구사 (미국 5년 거주)

<br />

## **Work Experiences**
### **당근** (강남구, 서울특별시)
**Site Reliability Engineer, Full Time, SRE팀** 2025.06 -
- 당근마켓/당근페이 겸직 (SRE팀 통합)
  - 당근페이와 당근 SRE팀 통합으로 인한 부서이동
  - 당근마켓과 당근페이의 인프라 환경을 일관성 있게 운영할 수 있도록 최적화 참여
- 서비스 전체 점검모드 활성화하는 툴 개발
  - DB 업그레이드 시 한 리전의 트래픽을 차단해야 하는 상황에서 수동 작업의 불편함 해소
  - 기존에 수동, 여러명이서 작업해야 했던 부분들을 정책화 + 관리툴 개발
  - 해당 작업 이후 트래픽 차단까지 걸린 시간이 약 30분 -> 5분으로 단축
- AWS CloudHSM 도입
  - 쿠팡 개인정보 유출 사건 이후 조치사항으로 JWT Signing에 사용하는 키의 접근관리 강화 필요
  - AWS CloudHSM, KMS를 Active/Standby로 사용할 수 있도록 환경 구축 및 부하테스트, 트러블슈팅 수행
  - KMS 단독으로 이용하는 것에 비해 연 약 80,000$ 절약
- 사내 eBPF 프로젝트 기여
  - eBPF를 통해 클러스터 내의 L3 네트워크 트래픽 정보를 메트릭으로 수집하는 DaemonSet 기여
  - 사내 UI툴에서 지나치게 비대한 트래픽 메트릭으로 인해 쿼리 과정에서 렌더링이 오래걸리는 이슈 발생
  - 항상 최신 데이터가 필요하지 않아서, 10분 단위 캐싱 및 Lazy Loading 도입으로 UI 렌더링 속도 향상

### **당근페이** (강남구, 서울특별시)
**Site Reliability Engineer, Full Time, SRE팀** 2024.07 -
- Karpenter 도입 + HPA 삽입으로 월 비용 10,000$ 감축
  - Karpenter 스케줄링 로직 관련 [사내 블로그 투고](https://medium.com/daangn/karpenter-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%B9%84%EC%9A%A9%EA%B3%BC-%EC%95%88%EC%A0%95%EC%84%B1-%EB%91%90%EB%A7%88%EB%A6%AC-%ED%86%A0%EB%81%BC-%EC%9E%A1%EA%B8%B0-ce8bd45ec8f2)
  - 서비스 워크로드들에 Disruption 과정에 안정성을 더하기 위해 Disruption Controller 개발
- Istio 환경 개선
  - 버전 업그레이드 방식을 Canary로 변경해 다운타임 제로 실현
  - Istio AttributeGen 도입, EnvoyFilter 추가로 메트릭 맥락 개선
  - Istio에 강하게 Coupling된 리소스를 위한 Helm Chart 작성, ArgoCD ApplicationSet을 통해 관리
- Mimir 도입으로 TSDB 메트릭 장기보관, Zone Aware한 메트릭 파이프라인 구성
  - Istio 메트릭의 효율적 관리로 메트릭 관련 DT 비용 20% 감소
- AWS 네트워크 구조 개편
  - 각 VPC로 분리되어 있던 네트워크 구조를 Centralized VPC를 통해 트래픽을 통제하도록 구성
  - AWS Network Firewall 도입을 통해 기존에 NACL + SG를 통해 관리하던 Outbound, Inbound 트래픽을 Suricata Rule로 통제하도록 개선
  - VPC 간 트래픽 이동을 중앙화된 TGW에 트래픽 특성 별 라우팅 테이블을 분리해 최소한의 변경사항으로 라우팅 설정이 가능하도록 조치
  - 보안팀에서 Network Firewall Suricata Rule을 효율적으로 관리할 수 있도록 별도 UI을 개발해 제공

**DevOps Engineer, Intern, 인프라실** 2023.06 - 2023.08
- 커밋, 컨테이너 이미지, Jira 티켓, Slack 메시지 통합 배포툴 리팩토링 및 UI 개발 (Go, React)
- 신규 서비스 출시 및 기존 서비스의 성능 개선을 위한 부하 테스트 설계 및 수행
- GitHub Action runner의 `Amazon Linux` -> `Ubuntu 22.04` 마이그레이션 참여


### **(주)피키** (마포구, 서울특별시)
**Software Engineer Intern, Dev Team** 2022.03 - 2022.09
- 다양한 국적의 팀원들로 구성된 다국적 팀에서 영어로 협업
- 프론트엔드 -> 데브옵스 -> 백엔드 순으로 업무 확장
- 모놀리식 백엔드를 마이크로서비스로 분리하여 EC2에서 AWS ECS + Fargate로 이전, 다운타임 하루 약 1시간에서 5분으로 **90% 감소**
- CI/CD 파이프라인 구성 및 인프라 관리 (GitHub Actions, Terraform)
- 신규 인플루언서 플랫폼 웹앱 개발 및 배포 (Next.js, FastAPI)
- Next.js 웹앱 유지보수 및 신규 컴포넌트 개발

<br />

## **Activities**
### **K8s 공식문서 번역**
-  1.27 버전 한글화 번역 참가

## **Certificates**
- AWS Solutions Architect - Associate (July 2023)   [(Credly)](https://www.credly.com/badges/c5bfe72a-461b-47e6-a0e1-3934968f717d)
- Certified Kubernetes Administrator (March 2024)   [(Credly)](https://www.credly.com/badges/fe5a9899-00d8-438f-a8d2-7b79fa3fe986)
- Certified Kubernetes Application Developer (April 2024)   [(Credly)](https://www.credly.com/badges/a417e062-cc35-44e6-a8aa-64081d56728e)
- Terraform Associate 003 (April 2025) [(Credly)](https://www.credly.com/badges/679d14ab-e575-49ed-b158-fda057c9a9cf)
- Kubernetes and Cloud Native Security Associate (August 2025)    [(Credly)](https://www.credly.com/badges/f487b10f-6e3f-4a7c-bcb7-c8f63c00306c)
- Certified Kubernetes Security Specialist (August 2025)    [(Credly)](https://www.credly.com/badges/9ae6d06e-29fc-49f6-8f3b-bddef496140a)
- Kubernetes and Cloud Native Associate (August 2025)   [(Credly)](https://www.credly.com/badges/fd15e431-7e74-4d47-8e3f-69355d0c9be5)
- Kubestronaut (August 2025)    [(Credly)](https://www.credly.com/badges/07d26a81-9b76-41fa-b6ad-bcddea184b3c)

<br />

## **Education**
### **소프트웨어학과 학사, 가천대학교** (성남시, 경기도) 2019.03 - 2025.02
- GPA 3.87/4.5
- 2022년 2학기 GPA 4.5 만점으로 전액장학금 수령
- 2023년 2학기 후 해외연수 대상자에 선정되어 Irvine, CA에서 2개월 가량 교육
