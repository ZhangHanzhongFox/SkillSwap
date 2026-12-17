# Database Design

> **Status: Draft — pending project owner's confirmation of the design rules below.** This is a logical schema proposed for Level 1.3; it is not an implemented database or migration.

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

### Decisions awaiting confirmation

| Decision | Proposed baseline (not yet approved) | Alternative |
| --- | --- | --- |
| Skills per post | At most one offered and one requested skill | Many skills per direction via a post_skills join table |
| Post deletion | Soft deletion | Hard deletion with dependent-comment cleanup and nullable request references |
| Topic with soft-deleted posts | Cannot be deleted while any post row remains | Archive when no visible posts remain |
| Proficiency scale | Five levels, 1–5 | Three levels, 1–3 |
| In-person location | Optional city/region, no precise address | Do not store a region in v1 |
| Completion confirmation | Once submitted, cannot be withdrawn | Permit withdrawal before both users confirm |

The proposed schema below illustrates the baseline only. Revise it after confirmation before writing SQL migrations. The proposed matching weights and detailed workflow are also subject to review.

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

## 4. Data Dictionary

All IDs use BIGINT GENERATED ALWAYS AS IDENTITY and are primary keys. All timestamps use TIMESTAMPTZ. Fields are NOT NULL unless explicitly marked nullable. Creation and initial update timestamps default to CURRENT_TIMESTAMP; the backend sets updated_at on changes. Foreign keys reference the corresponding table's id.

| Table | Fields and types (besides id) | Constraints and purpose |
| --- | --- | --- |
| users | username VARCHAR(50), password_hash TEXT, display_name VARCHAR(100), bio TEXT nullable, location VARCHAR(100) nullable, created_at, updated_at | Unique canonical username; store a password hash, never a plaintext password; optional coarse location only. |
| sessions | user_id BIGINT FK, token_hash TEXT, created_at, expires_at | Unique token hash, expires_at > created_at; session expires or is removed on logout. Raw random session token is only in the cookie. |
| topics | name VARCHAR(100), description TEXT, created_by BIGINT FK, created_at, updated_at | Unique canonical name, non-empty name. Only creator can modify or delete; restrict deletion while posts reference the topic. |
| skills | name VARCHAR(100), normalized_name VARCHAR(100), created_at | Unique normalized_name (trim and lowercase); require non-empty tag. Reuse existing row through an atomic upsert. |
| posts | user_id BIGINT FK, topic_id BIGINT FK, title VARCHAR(200), content TEXT, post_type VARCHAR(20), offered_skill_id BIGINT FK nullable, requested_skill_id BIGINT FK nullable, learning_mode VARCHAR(20), created_at, updated_at, deleted_at nullable | Non-empty title and content; validate post type, associated skill IDs and learning mode. deleted_at marks a soft-deleted post in this draft. |
| comments | post_id BIGINT FK, user_id BIGINT FK, content TEXT, created_at, updated_at | Non-empty content, author's permission required to edit/delete. Do not create comments on deleted posts. |
| user_skills | user_id BIGINT FK, skill_id BIGINT FK, direction VARCHAR(10), proficiency_level SMALLINT, learning_mode VARCHAR(20), description TEXT nullable, created_at, updated_at | UNIQUE(user_id, skill_id, direction); direction is offer or learn; level 1–5 in draft. Offer level is actual level; learn level is target level. |
| learning_requests | requester_id BIGINT FK, recipient_id BIGINT FK, post_id BIGINT FK nullable, requester_teaches_skill_id BIGINT FK nullable, recipient_teaches_skill_id BIGINT FK nullable, learning_mode VARCHAR(20), message TEXT, status VARCHAR(20), requester_confirmed BOOLEAN DEFAULT FALSE, recipient_confirmed BOOLEAN DEFAULT FALSE, created_at, updated_at, completed_at nullable | At least one teaching skill; requester differs from recipient; status defaults to pending; only completed requests have completed_at and both confirmations. |

### Valid values and consistency checks

- post_type: offer (only offered skill), request (only requested skill), exchange (both offered and requested skills).
- learning_mode on posts and user_skills: online, in_person, both. On requests: online or in_person, representing the chosen arrangement.
- proficiency_level (proposed): 1 Beginner, 2 Elementary, 3 Intermediate, 4 Advanced, 5 Expert.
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

Declined, cancelled and completed are terminal states. A confirmation is idempotent; the transaction locks the request row and checks its current status before updating the caller's flag. When both flags become true, set status to completed and completed_at in the same transaction. On cancellation clear completion flags to keep terminal-state checks consistent (a cancelled request is not completed). For this draft, confirmation cannot be withdrawn. If withdrawal is approved, add a transition that clears only the caller's flag while accepted.

## 6. Deletion and Authorization Policy

- Topic deletion: restrict with a foreign key; perform a creator check and delete in a transaction. Soft-deleted posts remain associated in this draft.
- Post deletion: set deleted_at and exclude deleted posts from normal search; preserve existing comments and learning requests as history. A deleted post cannot receive new comments or requests. Return a tombstone or hide its content when necessary.
- Comment deletion: physical deletion by the author only. If switching to physical post deletion, explicitly review dependent comment deletion and set request post_id to NULL to preserve history.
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

1. Confirm the outstanding design decisions and update this document and diagram.
2. Write versioned SQL migrations in dependency order: users, sessions, topics, skills, posts, comments, user_skills, learning_requests.
3. Seed sample users, topics, skill tags and posts, without real credentials or personal data.
4. Implement repository queries with pgx and exercise registration, forum CRUD, skill profiles and requests.
5. Test ownership checks, duplicate tags, invalid foreign keys, non-empty topic deletion, one-way and mutual requests, two simultaneous completion confirmations, expired sessions and matching order.
6. Review query performance and revise indexes only as needed.

This document is a planning artifact. No migrations, live database, API or application code have been created by this document. The owner should review the proposed rules before implementation.
