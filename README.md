# EventAtlas

**A Global Interactive Event Discovery Platform**

**Author:** Nima Mahanloo  
**Developer:** Nima Mahanloo  
**Copyright © 2026 Nima Mahanloo. All rights reserved.**

## Overview

EventAtlas is a proposed full-stack web application for discovering upcoming events on an interactive geographic map. The planned application will allow visitors to explore events by location, category, and search term, with event details and links to the original providers.

This repository is the **initial capstone proposal-stage scaffold**. At this stage, the client intentionally displays only the EventAtlas name on a blank page. The backend, database, mapping features, and external event integrations are planned work, not implemented features of this starter version.

## Technology Stack (Planned)

- **Frontend:** React, Vite, JavaScript, HTML, CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Maps:** Google Maps JavaScript API
- **Event data:** Ticketmaster Discovery API and other authorized event providers
- **Authentication:** JSON Web Tokens (JWT) and secure password hashing

## Current Repository Structure

```text
EventAtlas/
├── README.md
├── docs/
│   └── EventAtlas_Capstone_Proposal.pdf
└── client/
    ├── index.html
    ├── package.json
    └── src/
        ├── main.jsx
        └── style.css
```

## Run the Initial Client

Install Node.js, then run:

```bash
cd client
npm install
npm run dev
```

Open the local URL displayed by Vite (normally `http://localhost:5173/`). The initial page displays **EventAtlas**.

## Planned Capstone MVP

The proposed 58-hour MVP will include an event database and backend API, ingestion from a limited authorized event source, an interactive event map, category and keyword filtering, event detail views, and basic user preferences. Global multi-provider coverage, comprehensive public-safety layers, and advanced notifications are longer-term stretch goals.

## Project Proposal

See [EventAtlas Capstone Project Proposal](docs/EventAtlas_Capstone_Proposal.pdf) for the project goal, target users, data plan, schema, API risks, security, functionality, user flow, stretch goals, and development estimate.

## Security

Never commit real API keys, database credentials, user data, or `.env` files to this repository.

---

**Author & Developer:** Nima Mahanloo  
**Copyright © 2026 Nima Mahanloo. All rights reserved.**
