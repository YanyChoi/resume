# **Yany Choi**
☎️ (+82) 10-9465-9818 | 📫 yhc000818@gmail.com | [Github](https://github.com/YanyChoi) | [Linkedin](https://linkedin.com/in/yany-choi)

## **Summary**
- Site Reliability Engineer specialized in cloud-native infrastructure design and operations
- Expertise in improving system reliability and cost optimization for AWS and Kubernetes-based systems
- Native proficiency in both Korean and English (5 years of residency in the United States)

<br />

## **Work Experiences**
### **Karrot** (Seoul, South Korea)
**Site Reliability Engineer, Full Time, SRE Team** 2025.06 -
- Karrot/KarrotPay dual role (SRE team integration)
  - Transferred due to the integration of KarrotPay and Karrot SRE teams
  - Participated in optimizing infrastructure environments for consistent operations across Karrot and KarrotPay
- Developed service-wide maintenance mode activation tool
  - Addressed inefficiencies in manually blocking traffic in one region during DB upgrades
  - Standardized and automated manual processes previously requiring multiple team members
  - Reduced traffic blocking time from ~30 minutes to 5 minutes (83% improvement)
- Implemented AWS CloudHSM
  - Required to strengthen access control for JWT signing keys following the Coupang data breach incident
  - Built and load-tested Active/Standby configuration using AWS CloudHSM and KMS, performed troubleshooting
  - Saved approximately $80,000 annually compared to using KMS alone
- Contributed to internal eBPF project
  - Contributed to DaemonSet that collects L3 network traffic information as metrics using eBPF
  - Addressed rendering issues in internal UI tool caused by excessively large traffic metrics during queries
  - Improved UI rendering speed by implementing 10-minute caching and Lazy Loading, as real-time data was not always necessary

### **KarrotPay** (Seoul, South Korea)
**Site Reliability Engineer, Full Time, SRE Team** 2024.07 -
- Reduced monthly costs by $10,000 through Karpenter implementation and HPA integration
  - Published [company blog post](https://medium.com/daangn/karpenter-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%B9%84%EC%9A%A9%EA%B3%BC-%EC%95%88%EC%A0%95%EC%84%B1-%EB%91%90%EB%A7%88%EB%A6%AC-%ED%86%A0%EB%81%BC-%EC%9E%A1%EA%B8%B0-ce8bd45ec8f2) on Karpenter scheduling logic
  - Developed Disruption Controller to enhance stability during service workload disruptions
- Improved Istio environment
  - Achieved zero downtime by changing version upgrade method to Canary
  - Enhanced metric context by introducing Istio AttributeGen and adding EnvoyFilter
  - Created Helm Charts for resources tightly coupled to Istio, managed via ArgoCD ApplicationSet
- Implemented Mimir for long-term TSDB metric storage and configured zone-aware metric pipeline
  - Reduced metric-related data transfer costs by 20% through efficient Istio metric management
- Redesigned AWS network architecture
  - Restructured network from isolated VPCs to centralized VPC for traffic control
  - Improved traffic management by introducing AWS Network Firewall to control Outbound/Inbound traffic with Suricata Rules instead of NACL + SG
  - Centralized VPC traffic through TGW with routing tables separated by traffic characteristics, enabling routing configuration with minimal changes
  - Developed separate UI for security team to efficiently manage Network Firewall Suricata Rules

**DevOps Engineer, Intern, Infrastructure Team** 2023.06 - 2023.08
- Refactored integrated deployment tool combining commits, container images, Jira tickets, and Slack messages, and developed UI (Go, React)
- Designed and executed load tests for new service launches and existing service performance improvements
- Participated in GitHub Action runner migration from `Amazon Linux` to `Ubuntu 22.04`


### **Picky Inc.** (Seoul, South Korea)
**Software Engineer Intern, Dev Team** 2022.03 - 2022.09
- Collaborated in a multinational team with teammates from diverse countries, communicating entirely in English
- Expanded responsibilities from frontend → DevOps → backend
- Migrated monolithic backend to microservices, transitioning from EC2 to AWS ECS + Fargate, reducing daily downtime from ~1 hour to 5 minutes (**90% reduction**)
- Configured CI/CD pipeline and managed infrastructure (GitHub Actions, Terraform)
- Developed and deployed new influencer platform web app (Next.js, FastAPI)
- Maintained Next.js web app and developed new components

<br />

## **Activities**
### **Kubernetes Official Documentation Translation**
- Participated in Korean localization for version 1.27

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
### **Bachelor of Software, Gachon University** (Seongnam-si, Gyeonggi-do) 2019.03 - 2025.02
- GPA 3.87/4.5
- Received full scholarship for achieving perfect 4.5 GPA in Fall 2022
- Selected for overseas training program after Fall 2023, trained in Irvine, CA for approximately 2 months
