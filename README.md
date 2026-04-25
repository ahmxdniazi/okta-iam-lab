<div align="center">

<!-- BANNER -->
<img src="assets/banner.svg" alt="Okta IAM Project Banner" width="100%" />

<br/>
<br/>

![Okta](https://img.shields.io/badge/Okta-IAM%20Platform-007DC1?style=for-the-badge&logo=okta&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-00C853?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-IAM%20Analyst-FF6B35?style=for-the-badge)
![Version](https://img.shields.io/badge/Okta%20Version-2026.04.2E-6C63FF?style=for-the-badge)

</div>

---

## 📌 Project Overview

This repository documents a hands-on **Identity & Access Management (IAM)** implementation using **Okta's Universal Directory** — one of the most widely deployed IAM platforms in enterprise environments. The project demonstrates real-world tasks performed by an IAM Analyst including user lifecycle management, group-based access control, custom attribute configuration, and directory schema design.

> **Target Role:** Okta IAM Analyst | Identity & Access Management Engineer

---

## 🗂️ Table of Contents

- [Project Overview](#-project-overview)
- [Key Deliverables](#-key-deliverables)
- [Architecture & Workflow](#-architecture--workflow)
- [Screenshots](#-screenshots-walkthrough)
- [Skills Demonstrated](#-skills-demonstrated)
- [Technical Details](#-technical-details)
- [How to Replicate](#-how-to-replicate)

---

## ✅ Key Deliverables

| # | Task | Status |
|---|------|--------|
| 1 | Set up Okta Admin Console & Dashboard | ✅ Done |
| 2 | Created and managed Users (People) in Universal Directory | ✅ Done |
| 3 | Configured Groups (Finance, HR, Engineering) | ✅ Done |
| 4 | Assigned users to Groups with role-based access | ✅ Done |
| 5 | Modified User Profile Attributes (Profile Editor) | ✅ Done |
| 6 | Added Custom Attributes: `workingHours` & `employeeId` | ✅ Done |
| 7 | Populated custom fields: Working Hours & EMP ID per user | ✅ Done |

---

## 🏗️ Architecture & Workflow

```
Okta Org (Free Integrator Plan)
│
├── 👥 Universal Directory
│   ├── Users (People)
│   │   ├── Sajid Niazi       → sajidniazi@cyber.com
│   │   ├── Ayesha Sajid      → ayeshasajid@cyber.com
│   │   ├── Ali Waqar         → aliwaqar@cyber.com
│   │   ├── Hamza Khan        → hamzakhan@cyber.com
│   │   ├── Sarmad Farooq     → sarmadfarooq@cyber.com
│   │   └── Muhammad Ahmad    → [Admin Account]
│   │
│   └── 🗂️ Groups
│       ├── Finance       (2 users)
│       ├── HR            (0 users)
│       ├── Engineering   (0 users — pending assignments)
│       ├── Everyone      (6 users — auto-assigned)
│       └── Okta Administrators
│
├── 🧩 Profile Editor
│   ├── Base Attributes (login, firstName, lastName, email, etc.)
│   └── Custom Attributes
│       ├── workingHours  (string) → e.g., "9 am - 6 pm"
│       └── employeeId    (string) → e.g., "EMP-001"
│
└── 🔐 Security Monitoring
    └── ThreatInsight (Audit Mode) — 56% HealthInsight tasks completed
```

---

## 📸 Screenshots Walkthrough

### 1. Admin Dashboard
The central hub showing org status, task queue, org changes log, and security monitoring (ThreatInsight at 56% completion).

![Dashboard](screenshots/Dashboard.png)

---

### 2. People / Universal Directory
All users listed in Okta's Universal Directory with their status and account details.

![People](screenshots/People.png)

---

### 3. Adding a New Person
Demonstrating the user creation flow — filling in First Name, Last Name, Username, Primary Email, and Activation settings.

![Add Person](screenshots/Universal_Directory.png)

---

### 4. Groups Management
Shows all configured groups: Finance, HR, Engineering, Everyone, and Okta Administrators with member and app counts.

![Groups](screenshots/Groups.png)

---

### 5. Assigning People to Groups
Assigning users to the **Engineering** group — all users show "Pending user action" status (activation email not yet accepted).

![Assign People](screenshots/Assign_People.png)

---

### 6. Profile Editor — Attribute Schema
The Universal Directory Profile Editor showing all Base and Custom attributes defined for user profiles.

![Profile Editor](screenshots/Universal_Directory_1.png)

---

### 7. Custom Attributes (Working Hours & Employee ID)
Two custom attributes added to the Okta user schema: `workingHours` and `employeeId` — both of type string/Custom.

![Custom Attributes](screenshots/WH___EID.png)

---

### 8. Updating User Attributes
Editing a specific user's (Ali Waqar) profile attributes directly from the Admin Console.

![Changing Attributes](screenshots/Changing_user_s_attributes.png)

---

### 9. Working Hours Field Populated
Custom `workingHours` field filled in with value `9 am - 6 pm` for a user in the Engineering department.

![Working Hours](screenshots/Working_hours_fill.png)

---

### 10. Working Hours Attribute in Profile Editor
The `workingHours` custom attribute visible in the attribute list alongside all Base attributes.

![Working Hours Attribute](screenshots/Working_Hours.png)

---

## 🧠 Skills Demonstrated

### IAM Core Concepts
- ✔️ **User Lifecycle Management** — Create, activate, deactivate users
- ✔️ **Role-Based Access Control (RBAC)** — Group assignment for access scoping
- ✔️ **Directory Services** — Okta Universal Directory schema design
- ✔️ **Attribute-Based Access Control (ABAC)** — Custom attributes for fine-grained control
- ✔️ **User Provisioning** — Manual and automated user onboarding flows

### Okta Platform Skills
- ✔️ Okta Admin Console navigation
- ✔️ Profile Editor — adding and managing custom attributes
- ✔️ Group management and user assignment
- ✔️ Security monitoring & ThreatInsight configuration
- ✔️ Activation flows (Activate Now / Set Password & Activate)

### Security & Compliance Awareness
- ✔️ Principle of Least Privilege (PoLP) via group-based assignment
- ✔️ Audit trail awareness (Org Changes log)
- ✔️ ThreatInsight monitoring (IP threat detection)

---

## 🔧 Technical Details

| Component | Detail |
|-----------|--------|
| **Platform** | Okta Integrator Free Plan |
| **Version** | 2026.04.2 E |
| **Cell** | OK14 US Cell |
| **Admin Account** | Muhammad Ahmad (`isb-nu-integrator-7188680`) |
| **Total Users** | 6 (1 Active, 5 Pending user action) |
| **Groups Created** | Finance, HR, Engineering |
| **Custom Attributes** | `workingHours` (string), `employeeId` (string) |
| **Security Score** | 56% HealthInsight (10/18 tasks complete) |

---

## 🔄 How to Replicate

1. **Sign up** for a free [Okta Integrator Account](https://developer.okta.com/signup/)
2. Navigate to **Directory → People** and add users manually
3. Go to **Directory → Groups** and create department groups (Finance, HR, Engineering)
4. Assign users to groups via **Manage People** inside each group
5. Navigate to **Directory → Profile Editor** → Click on the **User** profile
6. Click **+ Add Attribute** to create custom fields (`workingHours`, `employeeId`)
7. Edit individual user profiles to populate the custom attributes
8. Monitor your org's security posture via **Dashboard → Security Monitoring**

---

## 📁 Repository Structure

```
okta-iam-project/
│
├── README.md                  ← You are here
├── assets/
│   └── banner.svg             ← Project banner
├── screenshots/               ← All implementation screenshots
│   ├── Dashboard.png
│   ├── People.png
│   ├── Universal_Directory.png
│   ├── Universal_Directory_1.png
│   ├── Groups.png
│   ├── Assign_People.png
│   ├── Changing_user_s_attributes.png
│   ├── WH___EID.png
│   ├── Working_hours_fill.png
│   └── Working_Hours.png
└── docs/
    ├── setup-guide.md         ← Step-by-step setup instructions
    └── attribute-schema.md    ← Full attribute schema reference
```

---

## 👤 Author

**Muhammad Ahmad**  
IAM / Cybersecurity Student | Aspiring Okta IAM Analyst  
National University, Islamabad

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github)](https://github.com)

---

<div align="center">

*Built with hands-on practice on the Okta platform — no simulations, all real.*

</div>
