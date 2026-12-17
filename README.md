<h1 align="center">Vedant Balachandra</h1>

<p align="center">
  <b>Cyber security analyst, Sydney.</b><br>
  I secure cloud and identity, test defences like an attacker, and write the code to automate it.
</p>

<p align="center">
  <a href="https://vedantbalachandra.com"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/vedant-balachandra-434597174">LinkedIn</a> ·
  <a href="mailto:vedantiyer098@gmail.com">Email</a>
</p>

<p align="center">
  <sub>Master of IT, Macquarie University · finishing December 2026 · open to cyber security roles in Sydney</sub>
</p>

---

## What I work on

| | |
|---|---|
| 🔐 **Identity and access** | IAM, RBAC, separation of duties, SailPoint IdentityIQ and Identity Security Cloud |
| ☁️ **Cloud security** | AWS IAM, EKS, least privilege, permission boundaries |
| 🛡️ **Detection and GRC** | MITRE ATT&CK, Sigma rules, NIST CSF 2.0, ISO 27001, SOC 2, CIS v8 |
| ⚙️ **Automation** | Python, Java, Terraform, Docker, Kubernetes, CI/CD |

---

## Projects, written as incident reports

Each one says what the problem was, what I did and what came out of it.

### 💸 [UPI Offline Mesh](https://github.com/vedant45/upi-offline-mesh)
**Problem:** UPI payments need internet at both ends. Offline, nothing happens.
**Approach:** The payer's phone creates an encrypted payment, untrusted nearby phones relay it, and a Spring Boot backend settles it.
- Hybrid encryption (RSA-2048 OAEP + AES-256-GCM): relays cannot read or alter a payment, and tampering is rejected before the ledger.
- Exactly-once settlement through an atomic claim on the SHA-256 of the ciphertext, with a unique index and optimistic locking as backstops.
- Replay protection with a signed 24-hour timestamp plus a per-payment nonce.

**Result:** A multithreaded test has 3 bridges upload the same packet at once. It asserts 1 settlement, 2 dropped duplicates and a single debit.

### 🔐 [GRC program, risk to controls](https://github.com/vedant45/GRC-)
A simulated 50-person clinic: 20 scored risks, 12 controls assessed, a NIST CSF 2.0 gap analysis and 6 tiered vendor reviews. One control set maps to ISO 27001, SOC 2, CIS v8 and NIST CSF.

### ☁️ [End-to-end DevOps on AWS EKS](https://github.com/vedant45/Complete-Devops)
Terraform-managed VPC and EKS, Dockerised apps, NGINX Ingress, Route 53 DNS, IAM access control, GitHub Actions CI and Argo CD delivery.

### 🧭 Live apps
- [**Sentari**](https://sentari.vercel.app/): data governance by API, built for the WeMakeDevs BackToMetadata Hackathon 2026.
- [**Nivasya**](https://nivasya.vercel.app/): a rental platform for international students. 5th place at the Macquarie Sym AI Hackathon.

---

## Work

| When | Where | What I did |
|---|---|---|
| Jul to Nov 2026 | **NSW Health**, Royal North Shore Hospital | Parallelised genomic analysis pipelines and traced a duplication bug that had inflated variant counts |
| 2025 | **Vividhata** | Real-time data ingestion platform: about 40% less manual work across 50+ users |
| Apr 2023 to Jul 2024 | **Securdi** | IdentityIQ deployment cut from **112 steps to one command**. Java role-migration plugin cut migration effort by **90%** |
| Mar to Oct 2022 | **Locobuzz** | AWS SQS utility cut message latency by about 30%. Backup services up 25% in reliability |

🏆 UNSW Peter Farrell Cup 2025, semi-finalist

---

<p align="center">
  <sub>Automate the repetitive. Secure the important. Observe the unknown.</sub>
</p>
