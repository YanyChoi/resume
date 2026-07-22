# Cover Letter — General Base (EN)

> Slots to customize per application are marked `[[ ... ]]`.
> Everything else stays fixed. Target: keep it under one page.

---

Dear Hiring Team,

I'm a Site Reliability Engineer at Karrot, Korea's largest local community marketplace, where I work on the infrastructure behind authentication, traffic control, and cloud cost at scale. I started my career at its fintech subsidiary, Karrot Pay, and moved to the parent company's SRE team in 2025. [[One sentence: why this company/role specifically — their scale, stack, or a challenge from the job posting.]]

The project I'm proudest of is designing Karrot's JWT signing-key infrastructure on AWS CloudHSM. The system had to harden key access control without disrupting authentication traffic of 65 million signing requests a day, and the requirements came from three directions at once: the auth service team owned performance, the security team owned key-access policy, and AWS advised on CloudHSM's constraints. I owned the architecture — the VPC and Kubernetes access-control design, and an Active/Standby failover setup with KMS to cover HSM outages — and turned each team's concerns into something verifiable, replacing debate with load-test results and written design docs. The system now runs in production, costs about $80,000/year less than a KMS-only design, and became the subject of my talk at AWS Summit.

That pattern — take a slow, risky, manual process and make it boring — runs through my work. I turned Karrot's service-wide maintenance mode, previously a hand-coordinated sequence across ALB, HAProxy, and Istio taking ~30 minutes, into a 5-minute self-service admin feature used across four regions. At Karrot Pay I cut compute costs by $10,000/month with Karpenter and HPA and published the lessons on our engineering blog, and rebuilt the AWS network architecture around a central inspection VPC with AWS Network Firewall.

[[2–3 sentences: connect the above to their situation — e.g., "I'd like to bring this to X's ___" — referencing something concrete about their product, infrastructure, or engineering culture.]]

I'd welcome the chance to talk about how I can contribute to your team.

Sincerely,
Yany Choi
(+82) 10-9465-9818 · yhc000818@gmail.com · github.com/YanyChoi

---

## Per-application checklist (5 minutes)

1. Fill the two `[[ ]]` slots — one "why them" sentence up top, one closing paragraph.
2. Swap the middle story if the role calls for it:
   - Security / scale / design ownership → keep CloudHSM (default).
   - Platform / developer experience → lead with the maintenance-mode tool and self-service cloud APIs.
   - Cost / efficiency / FinOps → lead with Karpenter ($10k/month) and the Mimir zone-local pipeline (20% transfer-cost cut).
3. Mirror the job posting's vocabulary (e.g., "reliability" vs. "platform engineering") in your slot sentences.
4. Replace "Dear Hiring Team" with a name if the posting gives one.
