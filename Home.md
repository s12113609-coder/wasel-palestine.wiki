Welcome to the wasel-palestine wiki!
# Wasel Palestine – Documentation Wiki

Smart Mobility & Checkpoint Intelligence Platform  
**Tech Stack:** Node.js · Express · PostgreSQL · Redis · Docker · Knex.js  
**Course:** Advanced Software Engineering – Spring 2026 | Dr. Amjad AbuHassan

---

## Features Index

| # | Feature | Endpoints | Auth |
|---|---------|-----------|------|
| **1** | Authentication | `POST /api/v1/auth/register` · `POST /api/v1/auth/login` · `POST /api/v1/auth/refresh` · `POST /api/v1/auth/logout` · `GET /api/v1/auth/me` | Public |
| **2** | Checkpoint Management | `GET /api/v1/checkpoints` · `POST /api/v1/checkpoints` · `GET /api/v1/checkpoints/:id` | Read: Public · Write: Moderator+ |
| **3** | Checkpoint Status History | `POST /api/v1/checkpoints/:id/status` · `GET /api/v1/checkpoints/:id/history` | Auth Required |
| **4** | Incident Management | `GET /api/v1/incidents` · `POST /api/v1/incidents` · `PATCH /api/v1/incidents/:id` · `DELETE /api/v1/incidents/:id` | Read: Public · Write: Moderator+ |
| **5** | Incident Audit Log | `GET /api/v1/incidents/:id/audit` | Moderator+ |
| **6** | Crowdsourced Reports | `GET /api/v1/reports` · `POST /api/v1/reports` · `GET /api/v1/reports/:id` | Post: Optional Auth |
| **7** | Community Voting | `POST /api/v1/reports/:id/vote` | Auth Required |
| **8** | Report Moderation | `PATCH /api/v1/reports/:id/moderate` | Moderator+ |
| **9** | Route Estimation | `GET /api/v1/routes/estimate` | Public |
| **10** | Alert Subscriptions | `POST /api/v1/alerts/subscriptions` · `GET /api/v1/alerts/subscriptions` · `DELETE /api/v1/alerts/subscriptions/:id` | Auth Required |
| **11** | Alert Feed | `GET /api/v1/alerts` · `PATCH /api/v1/alerts/:id/read` | Auth Required |
| **12** | Platform Stats (ORM) | `GET /api/v1/stats/overview` · `GET /api/v1/stats/checkpoints` · `GET /api/v1/stats/reports` | Public / Moderator+ |

---

## Wiki Pages

- [[System-Overview]]
- [[Architecture]]
- [[Database-Schema]]
- [[API-Design]]
- [[External-APIs]]
- [[Testing-Strategy]]
- [[Performance-Results]]
