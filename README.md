# Launch a Kubernetes Cluster on Amazon EKS

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?style=for-the-badge&logo=amazoneks&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![CloudFormation](https://img.shields.io/badge/CloudFormation-FF4F8B?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![IAM](https://img.shields.io/badge/AWS_IAM-DD344C?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)

**Author:** Edith Forestal
**GitHub:** [elforestal](https://github.com/elforestal)

---

## Overview

I provisioned a managed Kubernetes cluster on Amazon EKS using `eksctl`, which builds the cluster through CloudFormation stacks rather than direct API calls — making the entire deployment auditable and reproducible as infrastructure-as-code.

The security concept this project is built around: **AWS IAM and Kubernetes RBAC are independent authorization layers.** My IAM user held `AdministratorAccess` and could still not see the nodes running inside the cluster it had just created. Clearing the AWS gate does not clear the Kubernetes gate — the two must be bridged deliberately through an EKS access entry.

---

## Architecture

```mermaid
flowchart TD
    A["🔑 IAM Role<br/>nextwork-eks-instance-role"] -->|"Temporary credentials via IMDS<br/>no static access keys"| B

    B["💻 EC2 Admin Workstation<br/>Amazon Linux 2023 · t3.micro<br/>EC2 Instance Connect"]
    B -->|"eksctl create cluster"| C["⚙️ eksctl<br/>declarative cluster definition"]

    C -->|"generates stacks"| D["📋 CloudFormation<br/>infrastructure-as-code · audit trail"]

    D --> E["Stack 1 — Cluster<br/>dedicated VPC, subnets,<br/>route tables, gateways,<br/>control plane"]
    D --> F["Stack 2 — Node Group<br/>3 × t3.micro worker nodes<br/>autoscaling 1–3"]

    E --> G["☸️ Amazon EKS Cluster<br/>nextwork-eks-cluster"]
    F --> G

    H["🪪 IAM Access Entry<br/>AmazonEKSClusterAdminPolicy"] -->|"maps IAM principal<br/>to Kubernetes RBAC"| G

    classDef identity fill:#ffe8e8,stroke:#d62828,stroke-width:2px
    classDef compute fill:#fff4e6,stroke:#f77f00,stroke-width:2px
    classDef iac fill:#f3e8ff,stroke:#9d4edd,stroke-width:2px
    classDef cluster fill:#e8f4ff,stroke:#0077b6,stroke-width:2px

    class A,H identity
    class B,C compute
    class D,E,F iac
    class G cluster
```

---

## The Security Model: Two Independent Authorization Gates

```mermaid
flowchart TD
    A["👤 IAM Principal<br/>IAM Admin User"]

    A --> B{"Gate 1<br/>AWS IAM"}
    B -->|"❌ Denied"| X["No AWS API access<br/>cannot create or view cluster resource"]
    B -->|"✅ Allowed"| C["Cluster visible in EKS console<br/>AWS-level operations permitted"]

    C --> D{"Gate 2<br/>Kubernetes RBAC"}
    D -->|"🔴 No access entry"| Y["Cluster exists but nodes hidden<br/>no in-cluster authorization"]
    D -->|"🟢 Access entry mapped"| Z["Nodes and workloads visible<br/>in-cluster operations permitted"]

    classDef gate fill:#fff4e6,stroke:#f77f00,stroke-width:2px
    classDef deny fill:#ffe8e8,stroke:#d62828,stroke-width:2px
    classDef allow fill:#e8f5e9,stroke:#2d6a4f,stroke-width:2px

    class B,D gate
    class X,Y deny
    class C,Z allow
```

AWS permissions do not carry into the cluster. Kubernetes governs in-cluster access through its own RBAC model, so the EKS console can confirm a cluster exists while still hiding every node inside it.

I read this as **defense in depth for the control plane**: compromising AWS credentials alone does not hand an attacker control of the workloads running in the cluster. It is the same dual-gate pattern as a KMS key policy operating independently of IAM — two separate authorization systems, both of which must grant access.



<img width="901" height="317" alt="image" src="https://github.com/user-attachments/assets/11b4b7b0-f6ac-46ba-bdd1-f7b83132c24a" />



*Three `Ready` nodes and the node group, visible only after the access entry mapped my IAM principal into Kubernetes RBAC. Before that mapping, this panel was empty despite `AdministratorAccess` in AWS.*

The node addresses in this view are also evidence of network isolation: the worker nodes sit on `192.168.x.x` inside the VPC eksctl provisioned, while my admin EC2 instance runs on `172.31.x.x` in the account's default VPC. The cluster was built into its own purpose-created network boundary rather than inheriting the default one.

---

## What is Amazon EKS?

- ☸️ **Managed Kubernetes** — AWS runs the control plane, so I don't build, patch, and secure those components myself
- 🛡️ **Platform-level patching** — control plane vulnerabilities are handled by AWS across multiple Availability Zones
- 🔗 **AWS-native integration** — IAM for authentication, VPC for network isolation, CloudTrail for audit logging
- ⚖️ **Shared responsibility** — I still own node hardening, RBAC, workload permissions, and network policy

The last point is the one that matters in an interview: EKS moves the control plane into AWS's half of the shared responsibility model, but everything above it stays mine.

---

## What I Built

- 💻 **EC2 admin workstation** — Amazon Linux 2023 on t3.micro, accessed via EC2 Instance Connect
- 🔑 **IAM instance role** — temporary, auto-rotated credentials delivered through IMDS, no static access keys on the box
- ⚙️ **eksctl cluster definition** — name, node group, instance type, scaling limits, and pinned Kubernetes version in one declarative command
- 📋 **Two CloudFormation stacks** — cluster and node group provisioned separately for independent lifecycle management
- 🌐 **Purpose-built VPC** — subnets, route tables, security groups, NAT and internet gateways, isolated from the default VPC
- 🪪 **IAM access entry** — IAM principal mapped to Kubernetes RBAC via `AmazonEKSClusterAdminPolicy`

---

## Why eksctl and CloudFormation

`eksctl` does not provision resources itself — it translates a single `create cluster` command into CloudFormation stacks and lets CloudFormation execute the build. That indirection is where the security value lives.

- 📜 **Reviewable configuration** — the full cluster spec is one explicit command, not a sequence of console clicks I can't reconstruct later
- 📌 **Pinned version** — Kubernetes 1.33 declared up front, so the build doesn't drift between runs
- 📉 **Bounded scaling** — node autoscaling capped at 1–3, not unbounded growth
- 🕓 **Timestamped evidence trail** — the CloudFormation Events tab logs every provisioning action with a timestamp
- 🗂️ **Complete resource inventory** — the Resources tab enumerates everything the deployment owns
- 🧹 **Guaranteed teardown** — deleting the stacks removes everything they created, with no orphaned resources left billing or unmonitored

The cluster and node group were split across two stacks. That separation limits blast radius: a failed or rolled-back node group does not take the control plane and networking down with it.


<img width="437" height="404" alt="image" src="https://github.com/user-attachments/assets/b7eba2ed-5124-4724-bc98-48ab97a0cac1" />

*Both stacks reaching `CREATE_COMPLETE`. The cluster stack starts first at 16:23; the node group stack follows at 16:37 — worker capacity cannot be provisioned until the control plane exists.*

---

## Troubleshooting: Two Errors, Two Different Classes

**1. `eksctl: command not found`** — a tooling problem. Amazon Linux doesn't ship with eksctl, so I downloaded the binary and moved it into `/usr/local/bin`.


<img width="553" height="188" alt="Screenshot 2026-07-26 155947" src="https://github.com/user-attachments/assets/1b597a9e-c05b-4ed3-97a1-dcb00e7bcd01" />


*The first attempt at `eksctl create cluster`, before the binary was installed. Note the `^[[200~` prefix in the error — pasting a multi-line block into EC2 Instance Connect left a bracketed-paste escape sequence in the command string, so bash reported the mangled token rather than a clean `eksctl` miss. The root cause was the same: no binary on the PATH.*

**2. `cannot get role ARN for current session ... no EC2 IMDS role found`** — an identity problem. eksctl called STS `GetCallerIdentity` to establish who was running the command, the instance queried IMDS for role credentials, and found none.

The second error is the interesting one, and it isn't a misconfiguration — it's AWS working correctly. **A fresh EC2 instance has zero permissions by default.** Nothing can act against the account until an identity is explicitly granted. I resolved it with an IAM role rather than access keys, so the instance receives temporary, auto-rotated credentials instead of a long-lived secret sitting on disk.

---

## Least Privilege Gaps I'm Documenting Honestly

This was a lab build, and two configurations in it would not survive a production review. Naming them is the point.

| Configuration | Why it was used | What production requires |
|---|---|---|
| `AdministratorAccess` on the EC2 instance role | Full set of required services not known upfront | Scope to the specific EKS, EC2, CloudFormation, and `iam:PassRole` actions the build actually needs |
| Access entry at **cluster** scope | Walkthrough default; grants control of everything in the cluster | **Namespace** scope, containing a compromised identity to one section of the cluster |
| Default security group with SSH open to `0.0.0.0/0` | Launch wizard default | Restrict to a `/32`, or remove inbound SSH entirely and use an EC2 Instance Connect Endpoint — IAM-brokered access with no open inbound ports |

Public-facing SSH is one of the most scanned services on the internet. Tightening that single rule eliminates an entire class of brute-force and credential-stuffing traffic before it starts.

---

## What I'd Do Differently

- 📄 **eksctl YAML config file** instead of a long inline command — one versioned file to commit, peer-review, and re-apply, with no risk of a typo in the region or version flag
- 🏗️ **Terraform rebuild** — a `plan` step before anything provisions, so configuration drift is visible and every change to the cluster's security posture goes through the same review path as application code
- 🔐 **Supply chain hardening** — the install pulls the eksctl binary from GitHub releases via `curl`; in a pipeline I'd pin a version and verify the checksum rather than fetching "latest"

---

## Cost and Teardown

Amazon EKS is **not** AWS Free Tier eligible — $0.10 per hour per cluster, plus the EC2 nodes in the node group.

- 🗑️ Deleted both CloudFormation stacks (node group first, then cluster)
- 🖥️ Terminated the EC2 admin instance
- 🌐 Released the leftover Elastic IP address created for the cluster's NAT gateway
- ✅ Confirmed `DELETE_COMPLETE` on both stacks in the CloudFormation console

Cleanup is more than cost control. Orphaned resources are unmonitored attack surface — the same reason I don't leave stale credentials or unused IAM roles sitting in an account.

---

## Related Projects

- [aws-kms-dynamodb-encryption](https://github.com/elforestal/aws-kms-dynamodb-encryption) — dual-gate authorization via KMS key policy independent of IAM
- [aws-iam-access-control](https://github.com/elforestal/aws-iam-access-control) — tag-based least-privilege IAM for EC2
- [aws-terraform-s3-secure](https://github.com/elforestal/aws-terraform-s3-secure) — Terraform-provisioned S3 with full public access blocking

---
