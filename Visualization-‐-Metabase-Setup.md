# Metabase Setup for pullpulse

This document describes how to visualize **pullpulse** data using **Metabase**.
pullpulse stores all metrics in a local SQLite database, which Metabase can read directly.

No export, no agents, no additional services required.

## Overview

**Architecture:**

```
Docker Hub API
↓
pullpulse
↓ (SQLite) 
pulls.sqlite
↓ (read-only)
Metabase
```

## Prerequisites

- Docker + Docker Compose
- pullpulse running and collecting data
- At least one completed poll cycle (tables must exist)

## Docker Compose Example

Create a file called:
docker-compose.metabase.yml

```yaml
services:
  pullpulse:
    image: floibach/pullpulse:latest
    container_name: pullpulse
    volumes:
      - ./data:/data
    environment:
      - DB_PATH=/data/pulls.sqlite
      - LISTEN_ADDR=:8080
    restart: unless-stopped

  metabase:
    image: metabase/metabase:latest
    container_name: pullpulse-metabase
    ports:
      - "3000:3000"
    volumes:
      # SQLite database from pullpulse (read-only)
      - ./data:/data:ro

      # Metabase internal application database
      - ./metabase-data:/metabase-data
    environment:
      - MB_DB_FILE=/metabase-data/metabase.db
    restart: unless-stopped
```

Start the stack:
`docker compose -f docker-compose.metabase.yml up -d`
## Metabase Initial Setup
Open Metabase in your browser:`http://localhost:3000`

Follow the setup wizard:
* Choose language
* Create admin user
* Add database
* Database type: `SQLite`
* Database file path:`/data/pulls.sqlite`
* Database name: `pullpulse`
* Finish setup

## Relevant Tables
Table | Description
-- | --
targets | Configured tracking targets
repos | Discovered Docker Hub repositories
repo_snapshots | Raw pull count snapshots
repo_deltas | Derived deltas and rates

For analytics, `repo_deltas`is the primary table.

## Example Queries
### Pulls per Day (by repository)
```sql
SELECT
  r.namespace || '/' || r.name AS repo,
  date(d.to_ts_utc) AS day,
  SUM(d.delta) AS pulls
FROM repo_deltas d
JOIN repos r ON r.id = d.repo_id
GROUP BY repo, day
ORDER BY day DESC, pulls DESC;
```

**Visualization:**
* Bar chart
* X-axis: day
* Y-axis: pulls
* Breakout: repo

### Pulls per Hour (trend)
```sql
SELECT
  r.namespace || '/' || r.name AS repo,
  d.to_ts_utc AS timestamp,
  d.per_hour AS pulls_per_hour
FROM repo_deltas d
JOIN repos r ON r.id = d.repo_id
ORDER BY d.to_ts_utc;
```
**Visualization:**
* Line chart
* X-axis: timestamp
* Y-axis: pulls_per_hour
* Series: repo

### Total Pulls per Repository
```sql
SELECT
  r.namespace || '/' || r.name AS repo,
  MAX(s.pull_count) AS total_pulls
FROM repo_snapshots s
JOIN repos r ON r.id = s.repo_id
GROUP BY repo
ORDER BY total_pulls DESC;
```
**Visualization:**
Table or Bar chart

### Growth in the Last 7 Days
```sql
SELECT
  r.namespace || '/' || r.name AS repo,
  SUM(d.delta) AS pulls_last_7d
FROM repo_deltas d
JOIN repos r ON r.id = d.repo_id
WHERE d.to_ts_utc &gt;= datetime('now', '-7 days')
GROUP BY repo
ORDER BY pulls_last_7d DESC;
```

Useful to identify trending repositories.

## Recommended Dashboard Layout
**Dashboard:** _Docker Hub Pulls_
1. Suggested widgets:
1. Total pulls per repository
1. Pulls per day (stacked bar)
1. Pulls per hour (line)
1. Top growing repositories (last 7 days)

Optional filters:
* Repository
* Time range

## Notes on Data Quality
* `pull_count` is cumulative; deltas are derived
* Negative deltas may occur rarely (Docker Hub backend corrections)<
* You may clamp negative values if desired:
```sql 
CASE WHEN d.delta &lt; 0 THEN 0 ELSE d.delta END
```
## Read-Only Access (Recommended)
Metabase accesses the SQLite database **read-only**
This prevents accidental modifications and ensures pullpulse remains the single writer.

## Troubleshooting
**No tables visible**
* Ensure pullpulse has completed at least one poll
* Check that `/data/pulls.sqlite` exists inside the Metabase container

**Charts look empty**
* Verify data exists in `repo_deltas`
* Check time range filters in Metabase<

## Next Steps
Possible extensions:
* Export dashboards
* Create alerts (email / Slack)
* Add anomaly detection queries

---

_This setup is fully self-hosted and does not require any external services._</em></p><pre><code>
