# Product Overview

## Product Vision

SkillSwap aims to create an accessible community where people can learn from and teach one another through voluntary knowledge sharing.

## Target Audience

SkillSwap is open to the general public, regardless of educational background or professional experience.

## Learning Model

- Reciprocal skill exchange
- One-way voluntary teaching
- Online learning
- In-person learning

## Product Objectives

- Reduce financial barriers to learning.
- Promote community collaboration.
- Connect people with compatible skills and learning interests.
- Facilitate and manage peer-to-peer learning arrangements.

## User Roles

- Guest
- Registered User
- Learner
- Skill Provider

Learners and skill providers are not separate account types. A registered user may take on either or both roles.


## User Roles and Capabilities

| Role | Main goal | Key capabilities |
| --- | --- | --- |
| Guest | Discover learning opportunities | Browse topics and visible posts; register an account |
| Registered user | Participate in the community | Manage own content, skill profile and learning requests |
| Learner | Acquire a skill | Search or match with a provider; request help; confirm completion |
| Skill provider | Share a skill | Offer help, review incoming requests and confirm completion |

Learner and provider are contextual roles of the same registered account, not separate permissions.

## Core User Journey

```mermaid
flowchart TD
    A[Discover topics and posts] --> B[Register or log in]
    B --> C[Set offered and desired skills]
    C --> D{Find a learning partner}
    D -->|Browse or search| E[View post or profile]
    D -->|Weighted matching| E
    E --> F[Send learning request]
    F --> G{Recipient accepts?}
    G -->|No| H[Declined or continue searching]
    H --> D
    G -->|Yes| I[Learn online or in person]
    I --> J[Both participants confirm]
    J --> K[Completed learning arrangement]
```

## Learning Models

| Model | Example | Requirement |
| --- | --- | --- |
| One-way voluntary teaching | A teaches B guitar | One teaching direction; no payment or reciprocal teaching required |
| Reciprocal exchange | A teaches B guitar; B teaches A Mandarin | Both directions agreed voluntarily |
| Online | Participants use an external video meeting | No built-in conferencing in v1 |
| In person | Participants arrange a meeting in their city | Optional city or region; no precise address stored |
