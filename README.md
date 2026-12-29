<h1 align="center">Santhana Bharathi</h1>

<p align="center">
  <b>Cloud security engineer · Designing secure AWS/Azure and Kubernetes platforms for regulated (fintech) environments</b><br>
  DevSecOps Engineer at <b>StepChange</b>, Bangalore<br><br>
  <i>I design the identity, isolation and supply-chain controls that keep multi-tenant cloud platforms safe, and I own them from design to 2 a.m.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/santhanabharathir"><img src="https://img.shields.io/badge/LinkedIn-Santhana%20Bharathi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

```text
$ whoami
santhana — cloud, platform and security engineer

$ cat mission.txt
Build platforms that are secure and reliable
because of how they are built, not because of a checklist at the end.

$ ./scope --all
design → build → deliver → secure → run → prove

$ ./clients --list
fintech (regulated, security-first environments)

$ ./clouds --list
aws (primary), azure

$ ./cluster --harden
rbac · pod security · network isolation · supply-chain gates
```

---

## ♾️ One loop, one owner

```mermaid
flowchart LR
    A[Design] --> B[Build]
    B --> C[Deliver]
    C --> D[Secure]
    D --> E[Run]
    E --> F[Prove]
    F -. what we learn .-> A
```

| | What I own |
|---|---|
| 🧱 **Design** | AWS-primary and Azure, multi-account, multi-tenant SaaS. Identity and isolation boundaries are decided on day one. |
| 🔧 **Build** | Infrastructure as code and Kubernetes platforms other teams can reuse. |
| 🚀 **Deliver** | AWS and Azure deployments through GitOps and CI/CD, with safe environments and safe rollouts. |
| 🔐 **Secure** | IaC, image, secret and SAST/SCA gates that teams keep switched on. Least privilege. Small blast radius. |
| 🚨 **Run** | Alerts someone can act on. Rollback paths. Incident readiness. |
| 📑 **Prove** | ISO 27001, SOC 2 and GDPR evidence as a by-product of how the platform runs. |

---

## 🏦 Working with fintech clients

Fintech means regulated data, strict audits and little tolerance for downtime. That shapes how I work:

- **Security is a delivery requirement,** not a later phase. Controls ship with the platform.
- **Isolation by default.** Each client's data and environments stay separate, from IAM through to the network.
- **Evidence on demand.** Audit trails and compliance evidence (ISO 27001, SOC 2, GDPR) come from how the platform runs.
- **Change without fear.** Deployments are repeatable and reversible, so clients get releases without surprises.

## ☁️ Multi-cloud: AWS and Azure

- **AWS (primary):** multi-account baselines, SCPs, least-privilege IAM, Security Hub, GuardDuty, Config.
- **Azure:** deployments run alongside AWS under the same security and delivery standards.
- **One standard, two clouds:** the same IaC, pipeline gates and review practices regardless of provider.

## ☸️ Kubernetes security

- **Access:** RBAC and least privilege for people and workloads.
- **Workloads:** Pod Security standards so risky containers don't reach the cluster.
- **Network:** isolation between namespaces, tenants and environments.
- **Supply chain:** image, IaC and secret scanning, plus provenance, before anything is deployed.
- **Delivery:** GitOps, so every change is reviewed, versioned and reversible.

---

## 🔗 Software supply-chain security

Trust what you ship: know what's in an image, who built it, and refuse anything that can't prove it.

<table align="center">
  <tr>
    <td align="center" width="140"><img src="https://user-images.githubusercontent.com/5199289/136844524-1527b09f-c5cb-4aa9-be54-5aa92a6086c1.png" height="70" alt="Syft"><br><b>Syft</b><br><sub>SBOM generation</sub></td>
    <td align="center" width="140"><img src="https://user-images.githubusercontent.com/5199289/136855393-d0a9eef9-ccf1-4e2b-9d7c-7aad16a567e5.png" height="70" alt="Grype"><br><b>Grype</b><br><sub>Vulnerability scanning</sub></td>
    <td align="center" width="140"><img src="https://raw.githubusercontent.com/sigstore/community/main/artwork/cosign/icons/color/sigstore_cosign-icon-color.svg" height="70" alt="Cosign"><br><b>Cosign</b><br><sub>Image signing</sub></td>
    <td align="center" width="140"><img src="https://raw.githubusercontent.com/slsa-framework/slsa/main/resources/logo/SLSA-logo.svg" height="70" alt="SLSA"><br><b>SLSA</b><br><sub>Build provenance</sub></td>
    <td align="center" width="140"><img src="https://raw.githubusercontent.com/cncf/artwork/main/projects/kyverno/icon/color/kyverno-icon-color.svg" height="70" alt="Kyverno"><br><b>Kyverno</b><br><sub>Admission policy</sub></td>
  </tr>
</table>

```text
build → SBOM (Syft) → scan (Grype) → sign (Cosign) → provenance (SLSA) → verify at admission (Kyverno)
```

---

## ❓ The questions I won't skip

> **If this identity is compromised, how far can an attacker get?**

> **Can one tenant ever touch another tenant's data?**

> **Will developers use this control, or work around it?**

> **What happens when the control itself fails?**

> **Can we roll this back safely at 2 a.m.?**

---

## ⚖️ My rules

1. **Build it in, don't bolt it on.** Security and reliability are design inputs, not a final review.
2. **Make the safe path the easy path.** A guardrail that slows people down gets bypassed.
3. **Show the trade-offs.** Every design costs something. I write down what, and where it breaks.
4. **Label experiments as experiments.** Labs and reference architectures are called that. I don't invent production incidents for content.

*AI / LLM security comes up when it is a real control problem (data exfiltration, tool authorization). It is not the whole profile.*

---

## 🛠️ The kind of work I actually do

**Putting guardrails in the platform, not in a wiki.**

<details>
<summary><b>☁️ AWS: stop anyone from switching off the audit trail (SCP)</b></summary>

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ProtectAuditTrail",
    "Effect": "Deny",
    "Action": [
      "cloudtrail:StopLogging",
      "cloudtrail:DeleteTrail",
      "organizations:LeaveOrganization"
    ],
    "Resource": "*"
  }]
}
```
Applied at the organization level, so no account admin can undo it.
</details>

<details>
<summary><b>☸️ Kubernetes: every namespace starts locked down</b></summary>

```yaml
# Deny all traffic until a team opens exactly what it needs
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# Reject privileged and root containers at admission
apiVersion: v1
kind: Namespace
metadata:
  name: tenant-a
  labels:
    pod-security.kubernetes.io/enforce: restricted
```
</details>

**What that means day to day**

- Debugging why a pod can't reach a service once network isolation is on
- Writing and testing IAM and SCP changes so they don't lock out the people who need access
- Tuning scan gates so they catch real issues without blocking every build
- Planning a rollback before a deployment, not after it breaks
- Turning "can you show the auditor?" into something the pipeline already produces

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original.svg" height="40" alt="AWS" title="AWS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" height="40" alt="Azure" title="Azure">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" height="40" alt="Kubernetes" title="Kubernetes">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" height="40" alt="Terraform" title="Terraform">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/argocd/argocd-original.svg" height="40" alt="Argo CD" title="Argo CD">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/helm/helm-original.svg" height="40" alt="Helm" title="Helm">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="Docker" title="Docker">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/cncf/artwork/main/projects/kyverno/icon/color/kyverno-icon-color.svg" height="40" alt="Kyverno" title="Kyverno">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/sigstore/community/main/artwork/cosign/icons/color/sigstore_cosign-icon-color.svg" height="40" alt="Cosign" title="Cosign">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" height="40" alt="Bash" title="Bash">
</p>

---

<p align="center">
  Ask me about AWS and Azure deployments · Kubernetes security · fintech platform security · GitOps · DevSecOps pipelines · multi-tenant isolation · incident readiness<br><br>
  <a href="https://www.linkedin.com/in/santhanabharathir"><b>Let's talk →</b></a>
</p>
