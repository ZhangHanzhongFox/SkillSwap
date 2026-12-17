# Database Design

> **Status: Approved design rules — v1 (17 December 2026).** The project owner has confirmed all six database design decisions. This document defines the logical schema for Level 1.3; SQL migrations and application implementation are still pending.

## 1. Objectives

SkillSwap uses PostgreSQL to store accounts, forum content, skill profiles, sessions and peer-to-peer learning requests. A relational design provides referential integrity, explicit ownership, and transactional updates. The Go backend will access it through pgx and parameterized raw SQL (see [Technology Stack](technology-stack.md)).

## 2. Business Rules

### Confirmed requirements

- SkillSwap supports voluntary one-way help and reciprocal exchanges, both online and in person.
- Only the creator of a topic may update or delete it; non-empty topics cannot be deleted.
- Users may create, update and delete their own posts and comments, subject to the deletion lifecycle below.
- Users enter skill names freely; shared skill tags are normalized and centrally managed to prevent duplicate names.
- A learning request can originate from a post or a user profile; self-requests are not allowed.
- Both participants must confirm completion before a learning request is marked completed.
- Matching uses skills, proficiency and learning mode, with adjustable weights.

### Approved database design rules

| Decision | Confirmed rule |
| --- | --- |
| Skills per post | At most one offered skill and one requested skill; offer/request/exchange posts enforce the required direction(s). |
| Post deletion | Soft deletion using deleted_at; retain associated comments and request history. |
| Topic with soft-deleted posts | Deletion is prohibited while any post row references the topic, even if all posts are soft-deleted. |
| Proficiency scale | Five levels, 1–5, from Beginner to Expert. |
| In-person location | Optional city or region only; no precise addresses. |
| Completion confirmation | Once submitted, a participant cannot withdraw their confirmation. Both must confirm before completion. |

These six rules are approved by the project owner. The numerical matching weights remain initial tuning parameters rather than a confirmed fixed requirement.

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : authenticates
    USERS ||--o{ TOPICS : creates
    USERS ||--o{ POSTS : authors
    USERS ||--o{ COMMENTS : authors
    TOPICS ||--o{ POSTS : contains
    POSTS ||--o{ COMMENTS : receives
    USERS ||--o{ USER_SKILLS : declares
    SKILLS ||--o{ USER_SKILLS : describes
    SKILLS o|--o{ POSTS : offered
    SKILLS o|--o{ POSTS : requested
    USERS ||--o{ LEARNING_REQUESTS : initiates
    USERS ||--o{ LEARNING_REQUESTS : receives
    POSTS o|--o{ LEARNING_REQUESTS : originates
    SKILLS o|--o{ LEARNING_REQUESTS : requester_teaches
    SKILLS o|--o{ LEARNING_REQUESTS : recipient_teaches

    USERS {
        bigint id PK
        varchar username UK
        text password_hash
        varchar display_name
        text bio
        varchar location
        timestamptz created_at
        timestamptz updated_at
    }
    SESSIONS {
        bigint id PK
        bigint user_id FK
        text token_hash UK
        timestamptz created_at
        timestamptz expires_at
    }
    TOPICS {
        bigint id PK
        varchar name UK
        text description
        bigint created_by FK
        timestamptz created_at
        timestamptz updated_at
    }
    SKILLS {
        bigint id PK
        varchar name
        varchar normalized_name UK
        timestamptz created_at
    }
    POSTS {
        bigint id PK
        bigint user_id FK
        bigint topic_id FK
        varchar title
        text content
        varchar post_type
        bigint offered_skill_id FK
        bigint requested_skill_id FK
        varchar learning_mode
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    COMMENTS {
        bigint id PK
        bigint post_id FK
        bigint user_id FK
        text content
        timestamptz created_at
        timestamptz updated_at
    }
    USER_SKILLS {
        bigint id PK
        bigint user_id FK
        bigint skill_id FK
        varchar direction
        smallint proficiency_level
        varchar learning_mode
        text description
        timestamptz created_at
        timestamptz updated_at
    }
    LEARNING_REQUESTS {
        bigint id PK
        bigint requester_id FK
        bigint recipient_id FK
        bigint post_id FK
        bigint requester_teaches_skill_id FK
        bigint recipient_teaches_skill_id FK
        varchar learning_mode
        text message
        varchar status
        boolean requester_confirmed
        boolean recipient_confirmed
        timestamptz created_at
        timestamptz updated_at
        timestamptz completed_at
    }
```

### Relationship reference (text fallback)

| Parent entity | Child entity | Relationship |
| --- | --- | --- |
| users | sessions, topics, posts, comments, user_skills | One-to-many for each child table |
| topics | posts | One-to-many; all posts, including deleted posts, reference one topic |
| posts | comments | One-to-many; every comment references one post |
| skills | user_skills | One-to-many |
| skills | posts | Optional foreign key for each offered/requested direction |
| users | learning_requests | Two separate required foreign keys: requester and recipient |
| posts | learning_requests | Optional source post; profile-origin requests have no post |
| skills | learning_requests | Optional foreign keys for each participant’s teaching skill; at least one required |



## 4. Data Dictionary

All IDs use BIGINT GENERATED ALWAYS AS IDENTITY and are primary keys. All timestamps use TIMESTAMPTZ. Fields are NOT NULL unless explicitly marked nullable. Creation and initial update timestamps default to CURRENT_TIMESTAMP; the backend sets updated_at on changes. Foreign keys reference the corresponding table's id.

| Table | Fields and types (besides id) | Constraints and purpose |
| --- | --- | --- |
| users | username VARCHAR(50), password_hash TEXT, display_name VARCHAR(100), bio TEXT nullable, location VARCHAR(100) nullable, created_at, updated_at | Unique canonical username; store a password hash, never a plaintext password; optional coarse location only. |
| sessions | user_id BIGINT FK, token_hash TEXT, created_at, expires_at | Unique token hash, expires_at > created_at; session expires or is removed on logout. Raw random session token is only in the cookie. |
| topics | name VARCHAR(100), description TEXT, created_by BIGINT FK, created_at, updated_at | Unique canonical name, non-empty name. Only creator can modify or delete; restrict deletion while any post references the topic, including soft-deleted posts. |
| skills | name VARCHAR(100), normalized_name VARCHAR(100), created_at | Unique normalized_name (trim and lowercase); require non-empty tag. Reuse existing row through an atomic upsert. |
| posts | user_id BIGINT FK, topic_id BIGINT FK, title VARCHAR(200), content TEXT, post_type VARCHAR(20), offered_skill_id BIGINT FK nullable, requested_skill_id BIGINT FK nullable, learning_mode VARCHAR(20), created_at, updated_at, deleted_at nullable | Non-empty title and content; validate post type, associated skill IDs and learning mode. deleted_at marks a soft-deleted post; NULL indicates a visible post. |
| comments | post_id BIGINT FK, user_id BIGINT FK, content TEXT, created_at, updated_at | Non-empty content, author's permission required to edit/delete. Do not create comments on deleted posts. |
| user_skills | user_id BIGINT FK, skill_id BIGINT FK, direction VARCHAR(10), proficiency_level SMALLINT, learning_mode VARCHAR(20), description TEXT nullable, created_at, updated_at | UNIQUE(user_id, skill_id, direction); direction is offer or learn; level 1–5 (inclusive). Offer level is actual level; learn level is target level. |
| learning_requests | requester_id BIGINT FK, recipient_id BIGINT FK, post_id BIGINT FK nullable, requester_teaches_skill_id BIGINT FK nullable, recipient_teaches_skill_id BIGINT FK nullable, learning_mode VARCHAR(20), message TEXT, status VARCHAR(20), requester_confirmed BOOLEAN DEFAULT FALSE, recipient_confirmed BOOLEAN DEFAULT FALSE, created_at, updated_at, completed_at nullable | At least one teaching skill; requester differs from recipient; status defaults to pending; completed_at is non-null exactly when status is completed; both confirmation flags are true exactly when status is completed. A cancelled request may retain one prior confirmation. |

### Valid values and consistency checks

- post_type: offer (only offered skill), request (only requested skill), exchange (both offered and requested skills).
- learning_mode on posts and user_skills: online, in_person, both. On requests: online or in_person, representing the chosen arrangement.
- proficiency_level: 1 Beginner, 2 Elementary, 3 Intermediate, 4 Advanced, 5 Expert.
- A profile-origin request has a NULL post_id. A post-origin request references a live post authored by its recipient; offered/requested skills and the selected learning mode must be compatible with that post at request creation.
- A request with only one teaching skill represents one-way help; both non-null represent mutual exchange. Validate claimed teaching skills at creation. Keep historical request information when a participant removes a skill from their profile or edits the original post.

## 5. Learning Request Lifecycle

| Current state | Action | Authorized actor | Next state |
| --- | --- | --- | --- |
| pending | Accept | Recipient | accepted |
| pending | Decline | Recipient | declined |
| pending | Cancel | Requester | cancelled |
| accepted | Cancel before completion | Either participant | cancelled |
| accepted | Confirm completion | Either participant, for their own flag only | accepted if the other flag is false; completed otherwise |

Declined, cancelled and completed are terminal states. A confirmation is idempotent; the transaction locks the request row and checks its current status before updating the caller's flag. When both flags become true, set status to completed and completed_at in the same transaction. Confirmation flags are irreversible: never clear a previously confirmed flag, including on cancellation. Cancellation before completion is a separate terminal action, not a withdrawal of confirmation; a cancelled request may retain at most one confirmation and has no completed_at. Pending and declined requests have neither flag set. Once completed, the request cannot be cancelled or changed.

## 6. Deletion and Authorization Policy

- Topic deletion: restrict with a foreign key; perform a creator check and delete in a transaction. Soft-deleted posts remain associated and prevent topic deletion.
- Post deletion: set deleted_at and exclude deleted posts from normal search; preserve existing comments and learning requests as history. A deleted post cannot receive new comments or requests. Return a tombstone or hide its content when necessary.
- Comment deletion: physical deletion by the comment author only. Soft-deleting a post never cascades to its comments or learning requests.
- Skill definitions referenced by posts, profiles or requests cannot be deleted; removing a skill from a profile removes the corresponding user_skills row, not the shared skill tag.
- User deletion is outside v1. Restrict deletion of users referenced by content or requests; session records may cascade if account deletion is introduced later.
- Derive authenticated user IDs from server-side sessions. Never trust a client-supplied author ID, owner ID or confirmation flag. Only request participants can access their private requests or change their allowed states.

## 7. Matching Data and Proposed Scoring

Candidate selection joins offered and desired user_skills by skill_id, direction, proficiency level and learning_mode. Exclude the current user. Normalize skill names before comparison; use exact canonical tags rather than substring matching. Match candidates on compatible skill and learning mode, then rank by proficiency and preferences. In-person matches may compare coarse city/region when available; do not require precise addresses.

Proposed initial scoring (not a confirmed requirement): Score = 0.60 x skill compatibility + 0.25 x proficiency suitability + 0.15 x mode compatibility, with each component in [0, 1]. For one-way help, score the relevant teaching/learning direction; for mutual exchanges, evaluate both directions and combine their scores. An incompatible required skill or mode disqualifies a candidate before ranking. Prefer a teacher whose self-reported level meets the learner's target. Return deterministically ordered ties by user ID. Scores are computed on demand; no separate matches table is needed in v1. Tune thresholds and weights with sample users before implementation.

## 8. Integrity, Indexes and Transactions

- Use foreign keys and CHECK constraints for valid directions, modes, levels, post types and request states. Enforce non-empty fields and unique canonical usernames, topic names and skill names. Use server-side validation for cross-row constraints and authorization.
- Add indexes on sessions(user_id) and sessions(expires_at); topics(created_by); posts(topic_id, created_at), posts(user_id), posts(offered_skill_id), posts(requested_skill_id); comments(post_id, created_at), comments(user_id); user_skills(skill_id, direction, proficiency_level); learning_requests(requester_id, status), learning_requests(recipient_id, status), learning_requests(post_id), and teaching skill foreign keys.
- Primary keys and UNIQUE constraints already create indexes; avoid redundant indexes. Consider partial indexes for visible posts and active requests after testing query plans.
- Prevent duplicate active requests with identical participants, source and teaching-skill IDs, accounting for nullable columns (e.g. a partial unique expression index using COALESCE with an impossible ID value). Treat reversed participant/direction pairs as a workflow validation decision rather than silently merging distinct requests.
- Use transactions for creating normalized skill tags with dependent rows, enforcing an empty-topic deletion, and transitions of learning requests. For concurrent creation versus deletion, lock the relevant parent/request rows as appropriate and handle constraint errors.
- All SQL inputs must be parameterized. Never return password_hash or token_hash in API responses; use safe response DTOs. Cookies should be HttpOnly, Secure in production, and appropriately SameSite; protect state-changing requests against CSRF.

## 9. Implementation and Verification Plan

1. Review the approved design and use it as the baseline for implementation.
2. Write versioned SQL migrations in dependency order: users, sessions, topics, skills, posts, comments, user_skills, learning_requests.
3. Seed sample users, topics, skill tags and posts, without real credentials or personal data.
4. Implement repository queries with pgx and exercise registration, forum CRUD, skill profiles and requests.
5. Test ownership checks, duplicate tags, invalid foreign keys, non-empty topic deletion, one-way and mutual requests, two simultaneous completion confirmations, expired sessions and matching order.
6. Review query performance and revise indexes only as needed.

This document is a planning artifact. No migrations, live database, API or application code have been created by this document. The owner has confirmed the six database design rules; matching weights and implementation details will be validated during development.


## 10. Learning Request State Diagram

This visual summarizes the confirmed lifecycle in Section 5 without introducing additional states or actions.

```mermaid
stateDiagram-v2
    [*] --> Pending: Request created
    Pending --> Accepted: Recipient accepts
    Pending --> Declined: Recipient declines
    Pending --> Cancelled: Requester cancels
    Accepted --> Accepted: First participant confirms
    Accepted --> Completed: Other participant confirms
    Accepted --> Cancelled: Either participant cancels before completion
    Declined --> [*]
    Cancelled --> [*]
    Completed --> [*]
```

### Completion Invariants

| Status | Requester confirmed | Recipient confirmed | completed_at |
| --- | --- | --- | --- |
| pending | false | false | NULL |
| declined | false | false | NULL |
| accepted | false or true | false or true (not both true) | NULL |
| cancelled | false or true | false or true (not both true) | NULL |
| completed | true | true | Timestamp |

The accepted and cancelled states permit zero or one confirmation, never two. Confirmations are irreversible and only the relevant participant may set their flag while accepted.

### Proficiency Level Reference

| Value | Level | Meaning |
| --- | --- | --- |
| 1 | Beginner | New to the skill |
| 2 | Elementary | Understands basic concepts |
| 3 | Intermediate | Can perform common tasks independently |
| 4 | Advanced | Can perform complex tasks independently |
| 5 | Expert | Deep competence and ability to explain advanced concepts |

Levels are self-assessed for offered skills and represent target levels for desired skills.
