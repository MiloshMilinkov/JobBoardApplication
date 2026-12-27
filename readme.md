# Job Board API

An Express API for creating job listings, browsing them by page and looking up a single opening. Sequelize stores the listings in SQLite.

> **⚠️ View only — not open source.**
> This code is public for viewing only. Copying, modifying, deploying, redistributing or reusing any part of it (code, design, texts or branding), or using it to train AI models, is not allowed without written permission. See [LICENSE](LICENSE).

## Explore the API

| Request | Result |
| --- | --- |
| `GET /posts?page=1&limit=10` | A page of listings, with up to ten results by default. |
| `GET /posts/42` | Look up one ID. Missing IDs return **404**. |
| `POST /posts` | A new listing and a **201** response. |

### Create a sample listing

```json
{
  "title": "Frontend Developer",
  "companyName": "Example Studio",
  "payRange": "40–55 per hour",
  "workLocation": "Remote",
  "description": "Build accessible interfaces in Vue."
}
```

### Find it again

```http
GET /posts?filterByTittle=Frontend%20Developer&filterByLocation=Remote
```

The [search helper](server/Helpers/searchHelper.js) expects `filterByTittle` with two consecutive letters **t**. When that parameter is present, a listing matches either the exact title or the exact location. A location alone leaves the list unfiltered.

## Project status

The single-post lookup passes positional fields to a [constructor](server/models/JobPost.js) that expects one object. Use the list response to inspect saved field values until the lookup mapping is fixed.

The [Vue client](client/src/App.vue) is a starter shell. The current routes cover job posts. Accounts, applications and applicant tracking are outside this version.

## Local development

From the repository root, start the API on [localhost:3000/posts](http://localhost:3000/posts).

```sh
cd server
npm ci
npm run dev
```

The client has its own dependencies. Run `npm ci` and `npm run dev` inside `client/` in a second terminal. See the project guide for SQLite installation notes.

## How it was built

[Express routes](server/routes/jobPostRoutes.js) pass new listings through a [request object](server/DTOs/CreateJobPostDTO.js). The [repository](server/repository/jobPostRepository.js) handles pagination and queries against the [Sequelize model](server/database.js).

[Development workflow](https://github.com/MiloshMilinkov/claude-workflow) · [Project guide](CLAUDE.md)

## License

Copyright © 2024-2026 Miloš Milinkov. All rights reserved.

This project is proprietary and **not** open source. No licence is granted to use, copy, modify, deploy or distribute it. See [LICENSE](LICENSE) for the full terms. For permission requests, contact milos300399@gmail.com.

Security issues: see [SECURITY.md](SECURITY.md).
