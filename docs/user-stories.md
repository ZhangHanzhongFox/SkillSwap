# User Stories

## Must Have

### Authentication

- US01: As a visitor, I want to register an account so that I can participate in the community.
- US02: As a registered user, I want to log in and log out securely so that I can manage my account safely.

### Topics

- US03: As a user, I want to browse skill topics so that I can discover areas that match my interests.
- US04: As a registered user, I want to create topics so that the community can discuss additional skills.
- US05: As a topic creator, I want to edit my topics and delete empty topics so that I can maintain relevant information.

### Posts and Comments

- US06: As a registered user, I want to publish posts offering or requesting skills so that I can connect with learning partners.
- US07: As a user, I want to browse posts and view their details so that I can discover learning opportunities.
- US08: As a post author, I want to edit or delete my posts so that I can update my information.
- US09: As a registered user, I want to view and write comments so that I can discuss learning opportunities.
- US10: As a comment author, I want to edit or delete my comments so that I can manage my contributions.

## Should Have

- US11: As a registered user, I want to manage my skill profile so that others can understand what I can teach and wish to learn.
- US12: As a learner, I want to search and filter posts so that I can find suitable learning opportunities.
- US13: As a registered user, I want to discover compatible learning partners based on skills, proficiency levels and learning preferences.
- US14: As a user, I want to send skill-sharing requests through posts or user profiles so that I can arrange learning activities.
- US15: As a request recipient, I want to accept or decline incoming requests so that I can manage my availability.
- US16: As a participant, I want to track and manage learning arrangements, including mutual completion confirmation.
- US17: As a participant, I want to choose online or in-person learning so that the arrangement suits my preferences.

## Could Have

- US18: As a participant, I want to review completed learning experiences so that I can help others identify reliable learning partners.
- US19: As a registered user, I want to bookmark posts so that I can revisit them later.
- US20: As a registered user, I want to receive notifications so that I do not miss important updates.


## Acceptance Criteria and Priorities

The table is a concise verification checklist for the existing stories; the original priorities remain unchanged.

| ID | Priority | Capability | Acceptance criterion |
| --- | --- | --- | --- |
| US01 | Must | Register | Valid unique username and password create an account; duplicate username is rejected. |
| US02 | Must | Login/logout | Valid credentials establish a session; logout invalidates it. Invalid or expired sessions cannot authorize mutations. |
| US03 | Must | Browse topics | Available topics and visible posts can be opened. |
| US04 | Must | Create topic | Authenticated user can submit a valid topic; invalid data is rejected. |
| US05 | Must | Edit/delete topic | Only creator can edit or delete; any associated post, even soft-deleted, prevents deletion. |
| US06 | Must | Publish post | Authenticated user creates an Offer, Request or Exchange with valid skill directions and learning mode. |
| US07 | Must | Browse posts | Visible posts and details are accessible; deleted posts are excluded from normal browsing. |
| US08 | Must | Edit/delete post | Only author can edit or soft-delete; associated comments and requests are retained. |
| US09 | Must | Comments | Registered user can read comments and submit a valid comment to a visible post. |
| US10 | Must | Manage comments | Only comment author can edit or delete their comment. |
| US11 | Should | Skill profile | User adds or removes own offered/desired tags, level 1–5 and mode; normalized duplicate tags are reused. |
| US12 | Should | Search/filter | Results satisfy selected skill and mode filters; deleted posts are excluded. |
| US13 | Should | Match | Eligible partners are ranked by skill, proficiency and mode; current user is excluded. |
| US14 | Should | Send request | Valid request from a post or profile is created as pending; self-request is rejected. |
| US15 | Should | Respond | Only recipient of a pending request can accept or decline it. |
| US16 | Should | Track/complete | Participants see request status; each confirms independently, without withdrawal; both confirmations complete the request. |
| US17 | Should | Choose learning mode | Request records online or in-person mode compatible with the intended arrangement. |
| US18 | Could | Reviews | Future feature: participants may review completed experiences. |
| US19 | Could | Bookmarks | Future feature: registered users may save and revisit posts. |
| US20 | Could | Notifications | Future feature: users may receive relevant updates. |

## Use Case Overview

```mermaid
flowchart LR
    G[Guest] --> B[Browse topics and posts]
    G --> R[Register]
    U[Registered user] --> B
    U --> A[Log in or log out]
    U --> F[Create and manage own forum content]
    U --> S[Manage skill profile]
    U --> M[Search and match partners]
    U --> Q[Send and respond to requests]
    U --> C[Track and confirm learning]
```

Must-have forum and authentication stories form the first development milestone; should-have skill exchange stories extend the core application; could-have features remain optional.
