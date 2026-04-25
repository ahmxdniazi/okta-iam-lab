# 🛠️ Setup Guide — Okta IAM Lab

This guide walks through replicating the full Okta IAM lab environment from scratch.

---

## Prerequisites

- A free [Okta Integrator Account](https://developer.okta.com/signup/) (up to 100 MAU free)
- A browser (Chrome recommended)
- Basic understanding of IAM concepts

---

## Step 1: Create Your Okta Org

1. Go to https://developer.okta.com/signup/
2. Fill in your details and create an account
3. Verify your email
4. Log in to your Okta Admin Console at `https://your-org.okta.com/admin`

---

## Step 2: Add Users to People Directory

Navigate to **Directory → People → Add Person**

For each user, fill in:

| Field | Example |
|-------|---------|
| User type | User |
| First name | Sajid |
| Last name | Niazi |
| Username | sajidniazi@cyber.com |
| Primary email | sajidniazi@cyber.com |
| Activation | Activate now |

Repeat for all 5 users:
- Sajid Niazi — `sajidniazi@cyber.com`
- Ayesha Sajid — `ayeshasajid@cyber.com`
- Ali Waqar — `aliwaqar@cyber.com`
- Hamza Khan — `hamzakhan@cyber.com`
- Sarmad Farooq — `sarmadfarooq@cyber.com`

---

## Step 3: Create Groups

Navigate to **Directory → Groups → Add group**

Create the following groups:

| Group Name | Purpose |
|------------|---------|
| Finance | Finance department users |
| HR | Human Resources department users |
| Engineering | Engineering/Tech department users |

> **Note:** The `Everyone` and `Okta Administrators` groups are created automatically.

---

## Step 4: Assign Users to Groups

1. Click on the group (e.g., **Engineering**)
2. Go to the **People** tab
3. Click **Assign People**
4. Search for users and click the **+** button next to each
5. Click **Done**

---

## Step 5: Add Custom Attributes to User Profile

Navigate to **Directory → Profile Editor → User (Okta)**

Click **+ Add Attribute** and create:

### Custom Attribute 1: Working Hours

| Field | Value |
|-------|-------|
| Data type | String |
| Display name | Working hours |
| Variable name | `workingHours` |
| Description | Employee's working hours |
| Attribute required | No |

### Custom Attribute 2: Employee ID

| Field | Value |
|-------|-------|
| Data type | String |
| Display name | Employee ID |
| Variable name | `employeeId` |
| Description | Unique employee identifier |
| Attribute required | No |

---

## Step 6: Populate Custom Attributes for Users

1. Navigate to **Directory → People**
2. Click on a user (e.g., Ali Waqar)
3. Go to the **Profile** tab
4. Click **Edit**
5. Scroll down to the custom fields and fill in:
   - **Working hours:** `9 am - 6 pm`
   - **Employee ID:** `EMP-001`
6. Click **Save**

---

## Step 7: Verify Security Monitoring

Navigate to **Dashboard** and check:

- **Security Monitoring** widget — shows ThreatInsight health score
- Click **View HealthInsight** to see pending security tasks
- Review **Org Changes** log to confirm all changes are audited

---

## Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| Users stuck in "Pending user action" | Users need to check email and complete activation |
| Custom attribute not showing in profile | Wait a few seconds and refresh; Okta propagates changes |
| Can't find Profile Editor | It's under **Directory → Profile Editor**, not under Profile Sources |
| Group shows 0 people after assigning | Refresh the page; assignment may take a moment to reflect |

---

*Last updated: April 2026*
