# Requirements

## Functional Requirements

### Authentication

- Username and password registration.
- User login and logout.
- Backend authentication and authorization.

### Forum

- CRUD operations for topics, posts and comments.
- Three post types: Offer, Request and Exchange.
- Both online and in-person learning modes.

### Skill Profiles

- Users can specify skills they offer and wish to learn.
- Users can create skill tags through free-text input.
- Skill tags are normalized to reduce duplication.
- Users can specify proficiency levels and learning preferences.

### Skill Matching

- Match users based on skill compatibility, proficiency levels and learning modes.
- Support both reciprocal exchanges and one-way learning.
- Rank eligible candidates using a weighted matching algorithm.

### Learning Requests

- Send requests through posts or user profiles.
- Accept, decline or cancel requests.
- Track ongoing and completed learning arrangements.
- Require confirmation from both participants before completion.

## Business Rules

1. Only topic creators can edit or delete their topics.
2. Topics containing posts cannot be deleted.
3. Users can only edit or delete their own posts and comments.
4. Users cannot send learning requests to themselves.
5. Only request recipients can accept or decline requests.
6. Both participants must confirm completion.
7. Permission checks must be enforced by the backend.

## Non-functional Requirements

- Security
- Privacy
- Usability
- Accessibility
- Responsive design
- Data integrity
- Maintainability
- Reliability

## Out of Scope

- Monetary transactions
- Credit-based economy
- Real-time messaging
- Built-in video conferencing
- AI-based recommendation systems


## Functional Requirements Traceability

| ID | Requirement group | User stories | Verification |
| --- | --- | --- | --- |
| FR01 | Authentication and authorization | US01–US02 | Register, login, logout; reject unauthorized writes |
| FR02 | Topic CRUD | US03–US05 | Create, browse, edit and delete only empty owned topics |
| FR03 | Post CRUD and types | US06–US08 | Enforce ownership, skill direction, valid mode and soft deletion |
| FR04 | Comment CRUD | US09–US10 | Create on visible posts; only authors edit/delete |
| FR05 | Skill profiles | US11 | Normalize tags; validate levels 1–5, directions and modes |
| FR06 | Search and filtering | US12 | Filter visible posts by selected criteria |
| FR07 | Weighted partner matching | US13 | Filter incompatible candidates and rank compatible partners |
| FR08 | Learning request lifecycle | US14–US17 | Reject self-requests; enforce state/actor rules and dual confirmation |

## Authorization Matrix

| Operation | Guest | Authenticated user | Resource owner or participant |
| --- | --- | --- | --- |
| Browse visible topics/posts | Yes | Yes | Yes |
| Create topic/post/comment | No | Yes | Yes |
| Edit/delete topic | No | No, unless creator | Creator only; deletion requires zero post rows |
| Edit/delete post | No | No, unless author | Author only; deletion is soft |
| Edit/delete comment | No | No, unless author | Comment author only |
| Edit skill profile | No | Own profile only | Owner only |
| Send request | No | Yes, to another user | Requester initiates |
| View private requests | No | Own requests only | Both participants |
| Accept/decline pending request | No | No, unless recipient | Recipient only |
| Confirm completion | No | No, unless participant | Each participant confirms own flag once |

All rules must be enforced server-side. The database design defines the cancellation and state-transition details.

## Post Type Validation

| Type | Offered skill | Requested skill |
| --- | --- | --- |
| Offer | Required | Absent |
| Request | Absent | Required |
| Exchange | Required | Required |

Each direction has at most one skill. Valid modes are online, in-person or both; requests select one mode.

## Non-functional Verification Plan

| Requirement | Planned check |
| --- | --- |
| Security | Password hashing, session expiry, parameterized SQL, backend ownership and CSRF checks |
| Privacy | Do not expose password/session hashes; request data is participant-only; location is optional city/region only |
| Usability | Verify registration, posting and request flows with sample users |
| Accessibility | Keyboard navigation, meaningful labels, focus indicators and color contrast checks |
| Responsive design | Verify layouts on mobile and desktop widths |
| Data integrity | Foreign keys, uniqueness, valid values and transactional dual confirmation tests |
| Maintainability | Modular handlers/services/repositories, reviewed migrations and automated tests |
| Reliability | Validate error handling, invalid input and concurrent confirmation behavior |

## Matching and Request Workflow

```mermaid
flowchart TD
    A[User specifies skills and mode] --> B[Find compatible candidates]
    B --> C[Compute weighted ranking]
    C --> D[View post or profile]
    D --> E[Send request]
    E --> F[Recipient decides]
    F -->|Accept| G[Accepted]
    F -->|Decline| H[Declined]
    G --> I[Each participant confirms]
    I --> J{Both confirmed?}
    J -->|No| I
    J -->|Yes| K[Completed]
```

See [Database Design](database-design.md) for all terminal states, cancellation rules and confirmed database invariants.
