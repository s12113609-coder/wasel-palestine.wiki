# Database Schema

## Entity Relationships
users ──< refresh_tokens
users ──< checkpoints (reported_by)
users ──< incidents (reported_by, verified_by)
users ──< reports (submitted_by, moderated_by)
users ──< report_votes
users ──< alert_subscriptions
checkpoints ──< checkpoint_status_history
checkpoints ──< incidents
incidents ──< incident_audit_log
incidents ──< alerts
reports ──< report_votes
reports ──< report_audit_log
reports ──< reports (duplicate_of — self-referential)
alert_subscriptions ──< alerts

## Tables

### users
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | gen_random_uuid() |
| username | VARCHAR(50) UNIQUE | alphanumeric + underscore |
| email | VARCHAR(100) UNIQUE | normalized |
| password_hash | VARCHAR(255) | bcrypt cost 12 |
| role | VARCHAR(20) | citizen / moderator / admin |
| is_active | BOOLEAN | default true |
| reputation_score | INTEGER | +10 per verified report |

### checkpoints
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| name / name_ar | VARCHAR(100) | English + Arabic name |
| latitude / longitude | DECIMAL | |
| type | VARCHAR(30) | military / police / flying / crossing / other |
| region | VARCHAR(100) | Ramallah / Nablus / Hebron / etc. |
| is_active | BOOLEAN | default true |

### checkpoint_status_history
One row per status change.
Status: `open / closed / restricted / delayed / unknown`
FKs: `checkpoint_id → checkpoints`, `reported_by → users`, `verified_by → users`

### incidents
| Column | Type | Notes |
|--------|------|-------|
| type | VARCHAR(30) | closure / delay / accident / weather_hazard / military_operation / road_damage / other |
| severity | VARCHAR(20) | low / medium / high / critical |
| status | VARCHAR(20) | active / verified / resolved / closed |
| checkpoint_id | UUID FK | optional link to checkpoint |
| verified_by / verified_at | UUID / TIMESTAMPTZ | set on verify action |

### incident_audit_log
Immutable. Every create/update appends a row.
Fields: `incident_id`, `action`, `old_status`, `new_status`, `performed_by`, `notes`

### reports
| Column | Type | Notes |
|--------|------|-------|
| category | VARCHAR(30) | checkpoint_closure / delay / road_damage / hazard / protest / military / other |
| confidence_score | DECIMAL(4,2) | 0.6 auth / 0.3 anonymous, updated by votes |
| duplicate_of | UUID FK | self-referential |
| status | VARCHAR(20) | pending / verified / rejected / duplicate |

### report_votes
`UNIQUE(report_id, user_id)` — one vote per user.
`vote` = +1 or -1. Updates `confidence_score`.

### alert_subscriptions
Match by `region` (text) OR `latitude + longitude + radius_km` (geo) + optional `categories[]`.
`UNIQUE(user_id, region)` — upsert on duplicate.

### alerts
Auto-created when incident verified and matches subscription.
Fields: `subscription_id`, `incident_id`, `message`, `is_read`

## Indexes
```sql
idx_incidents_status      ON incidents(status)
idx_incidents_type        ON incidents(type)
idx_incidents_region      ON incidents(region)
idx_incidents_created_at  ON incidents(created_at DESC)
idx_incidents_location    ON incidents(latitude, longitude)
idx_reports_status        ON reports(status)
idx_reports_location      ON reports(latitude, longitude)
idx_checkpoint_status     ON checkpoint_status_history(checkpoint_id, created_at DESC)
idx_alerts_subscription   ON alerts(subscription_id, is_read)