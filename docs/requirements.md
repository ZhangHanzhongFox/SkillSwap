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
