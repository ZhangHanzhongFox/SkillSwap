# SkillSwap

**Learn together. Grow together.**

## Overview

SkillSwap is a community-driven web forum that enables people to share knowledge, discover new skills, and connect with others through voluntary peer-to-peer learning.

The platform supports both reciprocal skill exchanges and one-way knowledge sharing, without requiring monetary transactions. Users can participate in both online and in-person learning activities.

## Planned Features

- User registration and authentication
- Skill topics, posts and comments
- Skill offering, requesting and exchange posts
- Personal skill profiles
- Skill search and filtering
- Weighted skill matching
- Skill-sharing requests and status tracking
- Mutual confirmation of completed learning arrangements

## Technology Stack

- Frontend: React, TypeScript, Vite, Material UI
- Backend: Go, Gin
- Database: PostgreSQL
- Database access: pgx and parameterized raw SQL
- Authentication: PostgreSQL-backed sessions and cookies, with Argon2id password hashing
- Version control: Git and GitHub
- Containerization: Docker, deferred until after core development
- Deployment: Render (candidate platform)

See [Technology Stack](docs/technology-stack.md) for the rationale and architecture.

## Project Status

Product requirements, technology selection, and database design rules have been documented. SQL migrations and application implementation are still pending.

## Documentation

- [Product Overview](docs/product-overview.md)
- [User Stories](docs/user-stories.md)
- [Requirements](docs/requirements.md)
- [Technology Stack](docs/technology-stack.md)
- [Database Design](docs/database-design.md)

## Author

Zhang Hanzhong

## AI Usage Declaration

ChatGPT has been used to assist with product brainstorming, requirement analysis, user story refinement and technology selection. It has also assisted with database design planning, drafting planning documents and updating the repository documentation. AI-assisted design decisions and documentation require the author's review and understanding. No application code has been generated or implemented in this planning update.
