
```mermaid
graph TD
    A[Admin Login] --> B[2FA / Session Check]
    B --> C[Admin Dashboard Panel]

    subgraph "1. Dashboard Analytics and Insights"
        C --> D1[Revenue and Commission Metrics]
        D1 --> D1a[Total Commission Earned]
        D1 --> D1b[Stripe vs Cash Volume Split]
        D1 --> D1c[Monthly Revenue Trend Chart]
        D1 --> D1d[Recent Transactions Feed]

        C --> D2[Ride and Offer Analytics]
        D2 --> D2a[Active vs Completed Ride Counts]
        D2 --> D2b[Driver Utilization Chart]
        D2 --> D2c[Schedule Overview Calendar]
    end

    D2c ~~~ E1

    subgraph "2. User and Driver Management"
        C --> E1[Search and Filter Directory]
        E1 --> E2[Student and Employee Profiles]
        E1 --> E3[Driver Vehicle and Availability Profiles]
        E2 --> E4[View Ride History and Reports]
        E3 --> E5[View Vehicle Docs and Trip Logs]
        E4 --> F{Account Action}
        E5 --> F
        F -- Block --> F1[Suspend Account and Notify]
        F -- Enable --> F2[Reactivate Account]
        F -- Change Role --> F3[Update User Role / Permissions]
    end

    F3 ~~~ G1

    subgraph "3. Onboarding Verification Queue"
        C --> G1[Pending Verification Requests]
        G1 --> G2{Document Check}
        G2 -- Approve --> G3[Activate Profile and Notify User]
        G2 -- Reject --> G4[Reject with Reason and Alert User]
        G4 --> G5[User Re-submits Documents]
        G5 --> G2
    end

    G5 ~~~ H1

    subgraph "4. Financial Settlement and Wallets"
        C --> H1[Driver Withdrawal Requests]
        H1 --> H2{Review Payout Request}
        H2 -- Approve --> H3[Trigger Stripe Transfer to Connected Account]
        H3 --> H4[Update Wallet Balance and Mark Paid]
        H2 -- Reject --> H5[Reject Payout and Notify Driver]

        C --> H6[Manual Wallet Adjustments]
        H6 --> H7[Debit / Credit Driver Wallet]
        H7 --> H8[Log Adjustment Reason]
    end

    H8 ~~~ I1

    subgraph "5. Auditing Reports and Disputes"
        C --> I1[Report and Dispute Tickets]
        I1 --> I2{Investigate Ticket}
        I2 -- Resolve --> I3[Close Ticket and Notify Parties]
        I2 -- Escalate --> I4[Flag User and Restrict Account]
    end

    I4 ~~~ J1

    subgraph "6. Platform Configuration and CMS"
        C --> J1[Vehicle Type Management]
        J1 --> J2[Define Allowed Vehicle Categories]

        C --> J3[Geo Area Management]
        J3 --> J4[Create Operating Areas and GPS Radius]

        C --> J5[Content Management]
        J5 --> J6[Configure FAQs, Discounts and Site Pages]
    end

    J6 ~~~ K1

    subgraph "7. System and Risk Settings"
        C --> K1[Commission Rate Configuration]
        K1 --> K2[Set Commission %, Wallet Safety Limit, Late Fees]
    end
```



# HerPath Admin Panel — Structure Overview

**Flow:** Admin Login → 2FA / Session Check → Admin Dashboard Panel

---

## 1. Dashboard Analytics and Insights

**Revenue and Commission Metrics**
- Total Commission Earned
- Stripe vs Cash Volume Split
- Monthly Revenue Trend Chart
- Recent Transactions Feed

**Ride and Offer Analytics**
- Active vs Completed Ride Counts
- Driver Utilization Chart
- Schedule Overview Calendar

---

## 2. User and Driver Management

**Search and Filter Directory**
- Student and Employee Profiles
  - View Ride History and Reports
- Driver Vehicle and Availability Profiles
  - View Vehicle Docs and Trip Logs

**Account Action** (from either profile type)
- **Block** → Suspend Account and Notify
- **Enable** → Reactivate Account
- **Change Role** → Update User Role / Permissions

---

## 3. Onboarding Verification Queue

**Pending Verification Requests** → Document Check
- **Approve** → Activate Profile and Notify User
- **Reject** → Reject with Reason and Alert User → User Re-submits Documents → back to Document Check (loop)

---

## 4. Financial Settlement and Wallets

**Driver Withdrawal Requests** → Review Payout Request
- **Approve** → Trigger Stripe Transfer to Connected Account → Update Wallet Balance and Mark Paid
- **Reject** → Reject Payout and Notify Driver

**Manual Wallet Adjustments**
- Debit / Credit Driver Wallet → Log Adjustment Reason

---

## 5. Auditing, Reports and Disputes

**Report and Dispute Tickets** → Investigate Ticket
- **Resolve** → Close Ticket and Notify Parties
- **Escalate** → Flag User and Restrict Account

---

## 6. Platform Configuration and CMS

- **Vehicle Type Management** → Define Allowed Vehicle Categories
- **Geo Area Management** → Create Operating Areas and GPS Radius
- **Content Management** → Configure FAQs, Discounts and Site Pages

---

## 7. System and Risk Settings

- **Commission Rate Configuration** → Set Commission %, Wallet Safety Limit, Late Fees
