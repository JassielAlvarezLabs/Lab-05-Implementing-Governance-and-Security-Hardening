# Lab 05: Implementing Governance and Security Hardening

![RBAC](https://img.shields.io/badge/RBAC-0078D4?style=for-the-badge)
![Azure Policy](https://img.shields.io/badge/Azure_Policy-7C3AED?style=for-the-badge)
![Cost Management](https://img.shields.io/badge/Cost_Management-D97706?style=for-the-badge)
![NIST Cybersecurity Framework](https://img.shields.io/badge/NIST_Cybersecurity_Framework-1E3A8A?style=for-the-badge)

## Video Walkthrough

 [![Watch the Loom Walkthrough](https://img.shields.io/badge/Loom-Watch_the_Walkthrough-625DF5?style=for-the-badge&logo=loom&logoColor=white)](ADD-YOUR-LOOM-LINK-HERE) <-- Click Here!

---

## Overview

In this lab I set up governance on an Azure resource group using three controls:

- **Role-Based Access Control (RBAC):** who is allowed to do what
- **Azure Policy:** what configurations are allowed to be deployed
- **Cost Management Budgets:** how much can be spent, and who gets alerted when spend gets close to the limit

I then tested each control to prove that it blocks what it should and allows what it should.

---

## Architecture Diagram

![Lab 05 Architecture Diagram](architecture-diagram.png)

The Admin (Owner) account creates a test user in Microsoft Entra ID, then assigns a Reader role, a VM (Virtual Machine) size policy, and a monthly budget, all scoped to one resource group. The Junior Developer can only view resources. Azure Policy blocks VM sizes that are not on the approved list, and the budget sends email alerts when spend crosses its thresholds.

---

## What I Deployed

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-lab05-gov-jassiel` (Central US) | Scope for every control in this lab |
| Entra ID User | `junior-dev-jassiel` (display name: Junior Developer) | Test identity with limited access |
| Role Assignment | Reader, scoped to the resource group | View-only access, nothing else |
| Policy Assignment | `Restrict-VM-Sizes` | Only allows Standard_B1s and Standard_B1ms VMs |
| Budget | `Monthly-Lab-Budget` ($50, billing month) | 80% Actual and 100% Forecasted email alerts |

---

## NIST Cybersecurity Framework Mapping

| NIST CSF Function | Where It Shows Up in This Lab |
|---|---|
| **Identify** | Creating the Junior Developer user in Microsoft Entra ID before granting any access |
| **Protect** | The Reader role assignment (RBAC) and the VM size policy (Azure Policy) |
| **Detect** | The budget alerts that fire when spend crosses 80% actual or 100% forecasted |
| **Respond** | Receiving the budget alert email and knowing it needs to be investigated |
| **Recover** | Deleting the resource group and test user to return to a known clean state |

---

## Steps

### Phase 1: Create the Resource Group
- Created `rg-lab05-gov-jassiel` in Central US as the scope for all governance controls.

### Phase 2: RBAC (Create a User and Restrict Access)
- Created the user `junior-dev-jassiel` with the display name Junior Developer in Microsoft Entra ID.
- Assigned the **Reader** role to the user, scoped to the resource group only.
- New users start with zero permissions ("deny by default"), so access has to be granted on purpose.

### Phase 3: Verify Access (Permission Denied Test)
- Logged in as the Junior Developer in an incognito window.
- Confirmed the user could only see `rg-lab05-gov-jassiel`.
- Tried to create a Storage Account and received an **AuthorizationFailed** error, as expected.

### Phase 4: Azure Policy (Prevent Expensive Configurations)
- Assigned the built-in policy **Allowed virtual machine size SKUs** to the resource group.
- Named the assignment `Restrict-VM-Sizes`.
- Allowed only **Standard_B1s** and **Standard_B1ms** (SKU = Stock Keeping Unit, the VM size name).

### Phase 5: Test the Policy
- Tried to create a VM with **Standard_D2s_v3**: **Validation failed**, with Restrict-VM-Sizes named as the reason.
- Tried again with **Standard_B1s**: validation **passed**.
- Tested both directions: the policy blocks violations and allows approved sizes.

### Phase 6: Cost Management (Budget and Alerts)
- Created `Monthly-Lab-Budget` for $50, resetting every billing month.
- Alert 1: **Actual, 80%** (fires after $40 has been spent).
- Alert 2: **Forecasted, 100%** (fires early if the spending trend will pass $50).
- Set my email as the alert recipient.

### Clean Up
- Deleted the resource group, which also removed the policy assignment and budget scoped to it.
- Deleted the Junior Developer user from Entra ID, because unused identities add to the attack surface.
- Verified that both were gone.

---

## How the Three Controls Work Together

| Scenario | Control That Catches It |
|---|---|
| A junior developer tries to delete something | **RBAC:** Reader cannot write, so Azure returns AuthorizationFailed |
| An engineer tries to deploy an expensive VM size | **Azure Policy:** the Deny effect blocks it at validation, before any cost |
| A forgotten resource keeps running and spend spikes | **Budget:** an email alert fires at 80% actual spend |
| A compromised account spins up VMs for crypto mining | **Policy and Budget:** expensive sizes are blocked, and unusual spend triggers an alert |

---

## Key Takeaways

- **RBAC controls who can act. Azure Policy controls what can be deployed**, no matter who deploys it. A Deny policy even blocks the Owner account.
- **Least privilege:** give people the minimum access they need and nothing more.
- **A budget does not stop spending.** It is a monitoring and alerting tool, like a smoke detector. Someone still has to respond.
- **Actual alerts** report money already spent. **Forecasted alerts** give advance warning based on the spending trend.
- **Cost spikes are security signals.** An unexpected jump in spend can point to a misconfiguration or a compromised account.
- **Policy is not instant.** A new assignment can take 10 to 30 minutes to take effect.

---

## Skills Demonstrated

Microsoft Entra ID · Azure RBAC · Azure Policy · Azure Cost Management · Least Privilege · NIST CSF · Governance Testing
