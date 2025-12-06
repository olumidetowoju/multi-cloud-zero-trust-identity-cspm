# 🌐 Multi-Cloud Zero Trust • Identity • CSPM Platform  
### **SecureTheCloud Academy – Volume X**  
#### Hands-On Multi-Cloud Security Architecture for AWS, Azure, GCP, Kubernetes & SIEM

---

## 📘 Overview

This repository delivers a **full-scale, enterprise-grade multi-cloud security architecture**, combining:

- **Identity Federation** (AWS IAM Identity Center ↔ Azure Entra ID ↔ GCP WIF)  
- **Zero Trust Access Controls**  
- **Cloud Security Posture Management (CSPM)**  
- **IAM Drift Detection & Auto-Remediation**  
- **Multi-Cloud SIEM & Threat Correlation**  
- **Kubernetes Zero Trust & Workload Identity**  
- **Terraform Infrastructure-as-Code Governance**  
- **STC AI (MGF) Knowledge Graph Integration**

This is one of the **most comprehensive hands-on labs** available for multi-cloud security architects.

---

## 🏗️ Multi-Cloud Zero Trust Architecture  
### *(Clickable + Expandable Mermaid Diagram)*

<details>
<summary><strong>Click to Expand Multi-Cloud Zero Trust Architecture</strong></summary>

```mermaid
flowchart TD
    A[Multi-Cloud Zero Trust Security Platform] --> B1[AWS IAM Identity Center Federation]
    A --> B2[Azure Entra ID Federation + SCIM]
    A --> B3[GCP Workload Identity Federation]
    A --> C[CSPM Engine - Posture & IAM Automation]
    A --> D[Unified SIEM & Threat Detection]
    A --> E[Terraform + Policy-as-Code Governance]
    A --> F[Kubernetes Zero Trust & Workload Identity]

    %% Identity Federation Subnodes
    B1 --> B1a[SAML Federation]
    B1 --> B1b[SCIM Provisioning]
    B1 --> B1c[Permission Sets Mapping]

    B2 --> B2a[Conditional Access]
    B2 --> B2b[Security Groups → AWS Roles]

    B3 --> B3a[WIF Pools]
    B3 --> B3b[Sensitive Resource Access Control]

    %% CSPM Subnodes
    C --> C1[AWS Security Hub]
    C --> C2[Azure Defender + Compliance]
    C --> C3[GCP Security Command Center]
    C --> C4[IAM Drift Detection Engine]
    C --> C5[Auto-Remediation Policies]

    %% SIEM Nodes
    D --> D1[CloudTrail + Entra Logs + GCP Audit Logs]
    D --> D2[Grafana/Loki/Promtail Observability]
    D --> D3[Cross-Cloud Threat Correlation]
    D --> D4[Incident Response Workflow Engine]

    %% Terraform Governance
    E --> E1[OPA Policies]
    E --> E2[Terraform Multi-Cloud Modules]
    E --> E3[CI/CD Enforced Deployments]

    %% Kubernetes Security Module
    F --> F1[EKS Identity Mapping (IRSA)]
    F --> F2[AKS Workload Identity]
    F --> F3[GKE Workload Identity]
    F --> F4[Gatekeeper Admission Control]
    F --> F5[Falco Runtime Threat Detection]
```

</details>

---

## 📁 Repository Structure

```
multi-cloud-zero-trust-identity-cspm/
│
├── 00-architecture/
│   ├── diagrams/
│   └── sequence/
│
├── 01-identity-aws/
├── 02-identity-azure/
├── 03-identity-gcp/
│
├── 04-cspm/
├── 05-siem/
├── 06-kubernetes-zero-trust/
├── 07-terraform-governance/
│
├── instructors/
└── mgf-metadata/
```

---

## 🚀 DEPLOYMENT — Hands-On Labs

### **1️⃣ AWS Identity Federation**
```bash
terraform init
terraform apply -auto-approve \
  -var 'enable_sso_federation=true'
```

### **2️⃣ Azure Entra Federation**
```bash
az ad app create --display-name "AWS Federation"
az ad app federated-credential create ...
```

### **3️⃣ GCP Workload Identity Federation**
```bash
gcloud iam workload-identity-pools create stc-wif-pool
```

---

## 🛡️ CSPM Deployment

### **AWS Security Hub**
```bash
terraform apply -var 'enable_securityhub=true'
```

### **Azure Defender**
```bash
az security pricing create --tier 'standard'
```

### **GCP Security Command Center**
```bash
gcloud scc settings update --organization=ORG_ID --enable
```

---

## 👁️ SIEM + Threat Detection Deployment

Start Loki + Promtail:

```bash
docker-compose up -d
```

**Promtail parses:**

- AWS CloudTrail  
- Azure AD Sign-In Logs  
- GCP Audit Logs  

Dashboards included.

---

## ☸️ Kubernetes Zero Trust

### **EKS**
```bash
eksctl create cluster --with-oidc
```

### **AKS**
```bash
az aks update --enable-oidc-issuer
```

### **GKE**
```bash
gcloud container clusters update ... --workload-pool=...
```

---

## 🧠 Dual Instructor Experience (Ola + Olumide)

### **Ola (SecureTheCloud)**
- Zero Trust architecture  
- Identity theory  
- CSPM strategy  
- MGF Knowledge Graph Integration  

### **Olumide (StageCloud)**
- CLI delivery & troubleshooting  
- Terraform walkthroughs  
- Kubernetes hands-on  
- SIEM visualization  

This dual voice is what makes **SecureTheCloud Academy** truly unique.

---

## 🔗 MGF (STC AI) Integration

Stored in **/mgf-metadata**:

- `graph-nodes.yaml` – Identity, CSPM, SIEM, Kubernetes modules  
- `relationships.yaml` – system-to-system mapping  
- `sync-manifest.json` – STC AI reasoning manifest  

This repo becomes a **first-class Intelligence Core dataset**.

---

## 🎯 Outcome

A student completing this lab will be able to:

- Deploy **Multi-Cloud Zero Trust** architecture  
- Implement identity federation across AWS, Azure, GCP  
- Detect and remediate **IAM drift**  
- Correlate threats across clouds  
- Enforce **Terraform governance** at scale  
- Secure Kubernetes identity & runtime  
- Build a **portfolio-ready enterprise design**  

