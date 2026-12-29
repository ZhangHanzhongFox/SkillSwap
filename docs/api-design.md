# SkillSwap API design

**Stage 1 · Draft v1 · 29 December 2026**

Only `GET /api/health` is implemented. The other routes are a proposed agreement between the React client and the Gin server. Examples use fictional records. The first feature to implement is the topic list in section 4.

| Scope | User stories | Sections |
| --- | --- | --- |
| Core forum | US01–US10 | 3–6 |
| Skills, search, matching and learning requests | US11–US17 | 5, 7–9 |
| Future features | US18–US20 | Reviews, bookmarks and notifications are deferred. |

The [user stories](user-stories.md), [requirements](requirements.md), [database design](database-design.md) and [initial SQL migration](../database/migrations/001_initial_schema.up.sql) define the business rules. Route names, response formats, access to comments and profiles, pagination defaults and registration behaviour are proposed API choices. See section 10 for open decisions.

## 1. Reading an endpoint

| Part | Example | Meaning |
| --- | --- | --- |
| Server | `http://127.0.0.1:8080` | Local Gin process |
| Method and path | `GET /api/topics/{topic_id}/posts` | Read posts belonging to one topic |
| Path parameter | `/api/topics/3/posts` | Substitute the actual topic ID for the placeholder |
| Query parameters | `?page=2&limit=10` | Read the second page of ten results |
| Request body | `{"name":"Volleyball"}` | Data supplied when creating a topic |
| Response | `201 Created` and a Topic object | The server created a resource and returned it |

### Shared conventions for planned routes

- All paths below include `/api`. Send JSON bodies with `Content-Type: application/json`. Use `snake_case` keys. GET and DELETE take no body.
- A single resource is a JSON object. A collection returns `items`, `page`, `limit` and `total`. A successful `204` has no body. Never call `response.json()` on a 204.
- IDs are positive integers. Examples use JSON numbers within JavaScript's safe integer range. Timestamps use UTC ISO 8601 strings. The server supplies each new resource ID, authorship, timestamps and confirmation flags. Clients may identify related resources such as a recipient or source post.
- Lists default to `page=1&limit=20`. Require positive integers and reject a limit above 100. Reject invalid values with 400. Count matching visible rows before pagination. Pages beyond the end return 200 with an empty array. Default ordering is newest first by `created_at`, then `id` descending, unless specified otherwise.
- PATCH accepts one or more documented writable fields. Omitted fields keep their values. Accept explicit `null` only where clearing a field is allowed. Validate the resulting resource. Reject unknown or server-managed fields.
- **Public** permits guests. **Member** requires a valid server-side session. **Owner** or **participant** adds a resource-specific check. The server derives the caller from the session cookie and checks permissions on each request.
- Errors use an HTTP status plus a stable machine-readable code and a human-readable message. The optional `field` identifies an invalid input. Never include passwords, hashes, session tokens or database diagnostics in JSON.

```json
{
  "error": {
    "code": "topic_name_taken",
    "message": "A topic with this name already exists.",
    "field": "name"
  }
}
```

| Status | When to use it |
| --- | --- |
| 400 Bad Request | Malformed JSON, invalid ID, field, filter or field combination |
| 401 Unauthorized | Missing or expired session on a protected route, or invalid login credentials |
| 403 Forbidden | Caller lacks permission for a visible resource, or a CSRF check fails |
| 404 Not Found | Resource is missing, deleted or private to other participants |
| 409 Conflict | Duplicate resource, blocked deletion or invalid state transition |
| 415 Unsupported Media Type | A request with a body uses an unsupported content type |
| 500 Internal Server Error | Unexpected failure. Return a generic message. |

The route tables highlight resource-specific errors. The shared rules above also apply. A missing route in the current Gin skeleton may return plain text.

## 2. Health check · implemented

| Method | Path | Access | Input | Success |
| --- | --- | --- | --- | --- |
| GET | `/api/health` | Public | None | 200 Health |

Run `go run .` in the backend directory, then use a second terminal.

```bash
curl -i http://127.0.0.1:8080/api/health
```

```json
{"service":"SkillSwap API","status":"ok"}
```

This verifies that the HTTP handler responds. It does not query PostgreSQL. A 404 from `GET /api/topics` is expected until that route is registered.

## 3. Authentication · US01–US02

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/auth/register` | Public | Registration | 201 User | 400 invalid fields, 409 username taken |
| POST | `/api/auth/login` | Public | Credentials | 200 User + Set-Cookie | 401 invalid credentials |
| GET | `/api/auth/me` | Member | None | 200 User | 401 expired session |
| POST | `/api/auth/logout` | Member | None | 204, invalidate session and expire cookie | 401 missing session |

**Registration** requires a username and password. Trim and lowercase the username, then require 1–50 characters. A supplied display name must contain 1–100 characters after trimming. Default it to the username if omitted. A password must be a non-empty string and is used exactly as entered. Final password policy is a stage 9 decision.

```json
{
  "username": "fox",
  "password": "<example-password>",
  "display_name": "Fox"
}
```

**Credentials** contain only `username` and `password`. Registration creates the account. Login is a separate request that establishes a session. Failed logins use the same error for unknown usernames and incorrect passwords.

**User** is the safe profile returned to the client.

```json
{
  "id": 12,
  "username": "fox",
  "display_name": "Fox",
  "bio": null,
  "location": "Singapore"
}
```

The session token travels in an HttpOnly cookie. Store only its hash and expiry on the server. Use HTTPS and Secure cookies in production. Protect state-changing requests against CSRF. The exact cookie and CSRF configuration depends on the deployed frontend and API origins.

## 4. Topics · US03–US05

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/topics` | Public | Pagination | 200 Topic page | 400 invalid page |
| GET | `/api/topics/{topic_id}` | Public | Path ID | 200 Topic | 404 missing |
| POST | `/api/topics` | Member | Name and optional description | 201 Topic | 400 blank name, 409 duplicate |
| PATCH | `/api/topics/{topic_id}` | Creator | Name and/or description | 200 Topic | 403 wrong owner, 404 missing, 409 duplicate |
| DELETE | `/api/topics/{topic_id}` | Creator | Path ID | 204 | 403 wrong owner, 404 missing, 409 non-empty |

### 4.1 Browse topics

Request `GET /api/topics?page=1&limit=20`. The response below represents a site with one topic.

```json
{
  "items": [
    {
      "id": 3,
      "name": "Programming",
      "description": "Find a coding partner.",
      "created_by": 12,
      "created_at": "2026-12-29T08:00:00Z",
      "updated_at": "2026-12-29T08:00:00Z"
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 1
}
```

Each item is a **Topic**. The detail route returns one such object directly. An empty collection returns `{"items":[],"page":1,"limit":20,"total":0}`. A missing individual topic returns 404.

### 4.2 Create a topic

Request `POST /api/topics` as user 12.

```json
{
  "name": "Programming",
  "description": "Find a coding partner."
}
```

| Field | Type | Required | Validation |
| --- | --- | --- | --- |
| `name` | string | Yes | Trim, require 1–100 characters and compare names using lowercase trimmed text. |
| `description` | string | No | Default to the empty string when omitted. Reject null because the column is required. |

Return 201 with the Topic shown in section 4.1. The backend takes `created_by` from the session. A second request for `" programming "` conflicts with `"Programming"` and returns 409 with `topic_name_taken`.

### 4.3 Edit or delete

Request `PATCH /api/topics/3` to change the description only.

```json
{"description":"Discuss Java, Go and TypeScript."}
```

Return 200 with the updated Topic. Preserve its name, creator and creation time. Refresh `updated_at`.

For `DELETE /api/topics/3`, check the creator and the existence of **any** referencing post in the same transaction. A post still counts when it has a non-null `deleted_at`. A filtered list with zero visible posts cannot establish that the topic is empty.

```json
{
  "error": {
    "code": "topic_not_empty",
    "message": "This topic still has associated posts and cannot be deleted."
  }
}
```

Return 409 for this conflict. Successful deletion returns 204.

## 5. Posts and search · US06–US08, US12

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/topics/{topic_id}/posts` | Public | Filters and pagination | 200 Post page | 404 missing topic |
| GET | `/api/posts` | Public | Filters and pagination across topics | 200 Post page | 400 invalid filter |
| GET | `/api/posts/{post_id}` | Public | Path ID | 200 Post | 404 missing or deleted |
| POST | `/api/topics/{topic_id}/posts` | Member | Post input | 201 Post | 400 invalid directions, 404 missing topic |
| PATCH | `/api/posts/{post_id}` | Author | Subset of post input | 200 Post | 400 invalid result, 403 wrong author, 404 missing or deleted |
| DELETE | `/api/posts/{post_id}` | Author | Path ID | 204 | 403 wrong author, 404 missing or deleted |

**Post input** for `POST /api/topics/3/posts` from user 12.

```json
{
  "title": "Java for Python",
  "content": "I can teach Java and want to practise Python.",
  "post_type": "exchange",
  "offered_skill": "Java",
  "requested_skill": "Python",
  "learning_mode": "both"
}
```

Require a trimmed title of 1–200 characters, non-blank content, a post type and a mode. Valid modes are `online`, `in_person` and `both`. Skill fields accept a single free-text name each, resolved using section 7. On creation an unused direction can be omitted or null.

| Post type | offered_skill | requested_skill |
| --- | --- | --- |
| `offer` | Required | Absent |
| `request` | Absent | Required |
| `exchange` | Required | Required |

For example, to change this exchange to an offer, send `{"post_type":"offer","requested_skill":null}`. Leaving Python in place would violate the new type and return 400. The topic and author cannot change.

**Post** returned after creation, with skill names resolved to shared tags.

```json
{
  "id": 28,
  "topic_id": 3,
  "user_id": 12,
  "title": "Java for Python",
  "content": "I can teach Java and want to practise Python.",
  "post_type": "exchange",
  "offered_skill": {"id": 7, "name": "Java"},
  "requested_skill": {"id": 9, "name": "Python"},
  "learning_mode": "both",
  "created_at": "2026-12-29T08:10:00Z",
  "updated_at": "2026-12-29T08:10:00Z"
}
```

Unused skill fields return null. Deletion sets `deleted_at`. Omit deleted posts from lists, search and detail. Preserve comments and existing learning requests. Reject new comments and learning requests against a deleted post.

### Search examples

- `GET /api/topics/3/posts?keyword=Java&page=1&limit=10` searches title and content within topic 3.
- `GET /api/posts?offered_skill_id=7&learning_mode=online&post_type=exchange` finds exchanges that offer Java and support online learning.

Combine supplied filters with AND. Keyword matching is a case-insensitive substring search. Use exact tag IDs for `offered_skill_id` and `requested_skill_id`. A selected mode of `online` or `in_person` includes posts marked `both`. Filtering for `both` requires both modes. Omit a filter to allow all values.

## 6. Comments · US09–US10

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/posts/{post_id}/comments` | Member | Pagination | 200 Comment page, oldest first by creation time then ID | 404 missing or deleted post |
| GET | `/api/comments/{comment_id}` | Member | Path ID | 200 Comment | 404 missing comment or unavailable post |
| POST | `/api/posts/{post_id}/comments` | Member | Content | 201 Comment | 400 blank, 404 unavailable post |
| PATCH | `/api/comments/{comment_id}` | Comment author | Content | 200 Comment | 403 wrong author, 404 unavailable |
| DELETE | `/api/comments/{comment_id}` | Comment author | Path ID | 204 | 403 wrong author, 404 missing |

Create and edit accept `{"content":"Are you free on Saturday?"}`. Content must be a non-blank string. The server supplies the post and user IDs. Only the comment author can physically delete the comment, even when a different user wrote the post. Hide retained comments from normal reads and edits after their post is deleted.

```json
{
  "id": 36,
  "post_id": 28,
  "user_id": 21,
  "content": "Are you free on Saturday?",
  "created_at": "2026-12-29T08:12:00Z",
  "updated_at": "2026-12-29T08:12:00Z"
}
```

## 7. Profiles and skills · US11

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/users/{user_id}` | Member | Path ID | 200 User | 404 missing user |
| PATCH | `/api/me` | Member | Profile changes | 200 User | 400 invalid name or location |
| GET | `/api/skills` | Public | Optional `keyword` and pagination | 200 Skill page, name then ID ascending | 400 invalid query |
| GET | `/api/users/{user_id}/skills` | Member | Optional `direction` and pagination | 200 UserSkill page | 404 missing user |
| POST | `/api/me/skills` | Member | Skill entry | 201 UserSkill | 409 duplicate direction for skill |
| PATCH | `/api/me/skills/{entry_id}` | Entry owner | Level, mode and/or description | 200 UserSkill | 400 invalid level, 404 missing own entry |
| DELETE | `/api/me/skills/{entry_id}` | Entry owner | Path ID | 204 | 404 missing own entry |

Profile changes may include `display_name` (1–100 characters), `bio` and `location` (city or region only, up to 100 characters). Clear optional bio or location with null. Use the User shape in section 3.

A **Skill** is a shared tag such as `{"id":9,"name":"Python"}`. Search by case-insensitive name substring. For new entries and posts, trim the name, require 1–100 characters and reuse the tag with the same lowercase trimmed name. Resolve or create the tag atomically with the parent write.

**Skill entry** for user 21.

```json
{
  "skill_name": "Python",
  "direction": "offer",
  "proficiency_level": 4,
  "learning_mode": "online",
  "description": "Happy to teach beginners."
}
```

Only description is optional and nullable. The level is an integer from 1 to 5. For `offer` it is the teacher's current level. For `learn` it is the learner's target. Modes follow the post rules. Each user may have one entry per skill per direction.

**UserSkill** example. Use entry ID 54 to edit or remove this profile entry. Skill ID 9 continues to identify Python for everyone.

```json
{
  "id": 54,
  "user_id": 21,
  "skill": {"id": 9, "name": "Python"},
  "direction": "offer",
  "proficiency_level": 4,
  "learning_mode": "online",
  "description": "Happy to teach beginners."
}
```

## 8. Matching · US13

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/matches` | Member | Pagination, optional `learning_mode` of online or in_person | 200 Match page | 400 invalid mode |

Exclude the caller. Require at least one exact shared tag in complementary directions and a compatible mode. For a reciprocal exchange, find a mode that works for both directions. Rank eligible partners by skill compatibility, proficiency suitability and mode preference. Return scores from 0 to 1, highest first, breaking ties by ascending user ID. Weights remain tunable. Return an empty page if no partner qualifies.

A **Match** item from user 21's perspective, assuming both profiles contain the corresponding entries.

```json
{
  "user_id": 12,
  "display_name": "Fox",
  "you_can_teach": [{"id": 9, "name": "Python"}],
  "you_can_learn": [{"id": 7, "name": "Java"}],
  "compatible_modes": ["online"],
  "score": 0.91
}
```

## 9. Learning requests · US14–US17

| Method | Path | Access | Input | Success | Specific failures |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/learning-requests` | Member | Proposal | 201 LearningRequest | 400 self or invalid terms, 404 missing source, 409 active duplicate |
| GET | `/api/learning-requests` | Member | Pagination, optional `role` and `status` | 200 Own LearningRequest page | 400 invalid filter |
| GET | `/api/learning-requests/{request_id}` | Participant | Path ID | 200 LearningRequest | 404 private or missing |
| POST | `/api/learning-requests/{request_id}/accept` | Recipient | None | 200 LearningRequest | 403 wrong participant, 409 invalid state |
| POST | `/api/learning-requests/{request_id}/decline` | Recipient | None | 200 LearningRequest | 403 wrong participant, 409 invalid state |
| POST | `/api/learning-requests/{request_id}/cancel` | Eligible participant | None | 200 LearningRequest | 403 wrong participant, 409 invalid state |
| PUT | `/api/learning-requests/{request_id}/confirmation` | Participant | None | 200 LearningRequest | 409 invalid state |

All reads and actions are private. Return 404 to non-participants. A participant with the wrong role receives 403. The list defaults to incoming and outgoing requests across all states. Filter by `role=requester` or `role=recipient`, and by a status from the table below.

### 9.1 Create a proposal

User 21 responds to post 28. The author of that post is the recipient. The author offers Java and wants Python, so the requester teaches Python and the recipient teaches Java.

```json
{
  "recipient_id": 12,
  "post_id": 28,
  "requester_teaches_skill_id": 9,
  "recipient_teaches_skill_id": 7,
  "learning_mode": "online",
  "message": "Would you like to practise together this Saturday?"
}
```

- Require a different recipient, at least one teaching skill, one concrete mode (`online` or `in_person`) and a message string. Omit or set an unused teaching direction to null.
- **From a post**, require a live post by the recipient. Map its offered skill to the recipient and its requested skill to the requester. Validate both directions and the chosen mode against the post. Check the requester's claimed teaching skill against their offers.
- **From a profile**, omit `post_id` or send null. Check the proposed teaching skills and mode against the relevant profiles. A proposal with just one teaching direction is valid.
- Reject an existing pending or accepted request with the same ordered participants, source and teaching skill IDs, including nulls. Changing the message or mode alone does not make a second active request distinct.
- Keep the original terms if a post is later edited or removed, or if someone removes a skill entry.

For example, user 21 could instead ask to learn Java from user 12's profile if user 12 offers online Java lessons. The absence of a source post and a skill taught by user 21 makes this a one-way profile request.

```json
{
  "recipient_id": 12,
  "recipient_teaches_skill_id": 7,
  "learning_mode": "online",
  "message": "Could you help me understand Java interfaces?"
}
```

**LearningRequest** immediately after creating the two-way proposal from post 28.

```json
{
  "id": 62,
  "requester_id": 21,
  "recipient_id": 12,
  "post_id": 28,
  "requester_teaches_skill_id": 9,
  "recipient_teaches_skill_id": 7,
  "learning_mode": "online",
  "message": "Would you like to practise together this Saturday?",
  "status": "pending",
  "requester_confirmed": false,
  "recipient_confirmed": false,
  "created_at": "2026-12-29T08:15:00Z",
  "updated_at": "2026-12-29T08:15:00Z",
  "completed_at": null
}
```

### 9.2 Transitions

| Initial status | Action | Caller | Result |
| --- | --- | --- | --- |
| pending | accept | Recipient | accepted |
| pending | decline | Recipient | declined |
| pending | cancel | Requester | cancelled |
| accepted | cancel | Either participant | cancelled, retaining any prior confirmation |
| accepted | confirm | First participant | accepted, only their flag is true |
| accepted | confirm | Other participant | completed, both flags true and completion time recorded |
| accepted or completed | Repeat an already recorded confirmation | Same participant | 200 with the unchanged resource |

Declined, cancelled and completed are terminal. Replaying a completed confirmation is a read of the existing result. There is no route to withdraw confirmation. A cancelled request can retain one flag but has no completion time. Reject other invalid transitions with 409. Lock and recheck the row in a transaction so two concurrent confirmations cannot overwrite one another.

## 10. Implementation checklist

| Stage | First observable check |
| --- | --- |
| 1 · Design | Health returns 200. A missing route returns 404. Review the Topic request and response examples. |
| 2–4 · Storage | Verify the migration on a development database. Confirm the topic query returns the fields in section 4. |
| 5 · Topic API | Test an empty list, a populated list, a missing ID and invalid pagination. |
| 6–8 · Client | Render `items`, handle an empty array and distinguish an error response from an empty result. |
| 9 · Accounts | Reject duplicate usernames, verify session creation and check that logout invalidates the session. |
| 10 · Forum | Test another user's edits, a non-empty topic with only deleted posts, and invalid post directions. |
| 11 · Exchange | Test private access, duplicate active requests, cancellation after one confirmation and simultaneous confirmations. |

### Decisions to revisit before implementation

- This draft follows the repository's US09 wording by limiting comment reads to members. Profile reads are also member-only. Decide whether guests should see either.
- Earlier planning mentioned topic administrators and hidden posts. The current repository lacks role assignments and a moderation state. Keep moderation separate from author deletion. If moderation is in scope, define its permissions, storage and endpoints before stage 10.
- Confirm the session and CSRF details before stage 9. Review the profile checks for teaching skills and tune matching weights with sample users before stage 11.
