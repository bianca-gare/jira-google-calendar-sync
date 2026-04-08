# Jira ↔ Google Calendar: Automated Worklog Integration

> **Architecture:** 100% Serverless · **Language:** Python 3.11 · **Runtime:** Bitbucket Pipelines (scheduled)

A serverless automation that reads calendar events from **Google Calendar** and registers them as **Jira Worklogs** — eliminating manual timesheet entry entirely.

---

## Business Problem

A team of analysts was required to fill in weekly timesheets by manually logging work hours in Jira Worklogs. Since all their work was already reflected in Google Calendar events (meetings, reviews, planning sessions, etc.), this was pure duplication.

The manual process was error-prone, time-consuming, and consistently delayed — analysts forgot to log hours, mixed up durations, or logged on the wrong issue.

**Impact after implementation:**
- 100% of manual weekly timesheet entry eliminated for the team
- Hours logged automatically every week based on real calendar data
- Idempotent — safe to rerun without creating duplicate worklogs
- Smart filtering ignores non-billable events (OOO, focus time, declined meetings, all-day events, private events)
- Retroactive backfill supported for missed weeks

---

## How It Works

```
analysts.txt
      │
      ▼
Google Calendar API  ──►  main_integration.py  ──►  Jira REST API v2
(per analyst)             (Bitbucket Pipeline)       (POST /worklog)
                               │
                         integration_core.py  ◄── shared module
                               │
                         retroactive_load.py   ──►  Jira REST API v2
                         (manual run)                (POST /worklog)

                         dry_run.py            ──►  (log only — no Jira calls)
                         (local testing)

                         delete_worklogs.py    ──►  Jira REST API v3
                         (Excel-based delete)        (DELETE /worklog)

                         delete_worklogs_filter.py ──► Jira REST API v3
                         (interactive delete)          (DELETE /worklog)

                         migrate_worklogs.py   ──►  Jira REST API v3
                         (issue migration)           (DELETE + POST /worklog)
```

### Weekly automated flow

1. Bitbucket Pipeline runs on schedule (every Monday morning)
2. Script reads analyst emails from `analysts.txt`
3. Calculates the previous week's date range (Monday–Sunday, UTC)
4. For each analyst:
   - Authenticates to Google Calendar via Service Account with email impersonation
   - Fetches all events for the period (max 1,000)
   - Applies filtering rules (see below)
   - Extracts Jira issue key from event title via regex
   - Checks for existing worklog (anti-duplicate mechanism)
   - Registers worklog in Jira with full event metadata

---

## Event Filtering Rules

The bot automatically **ignores** events matching any of the conditions below:

| Condition | Reason |
|---|---|
| `eventType != "default"` | Not a standard event — discards Tasks, OOO, Focus Time, Working Location, Appointment Schedules |
| Title contains `"vacation reminder"` (case-insensitive) | Non-billable |
| `start.date` present but `start.dateTime` absent | All-day event — no defined time |
| `visibility == "private"` | Marked as private by the analyst |
| Analyst's `responseStatus` is `declined`, `tentative`, or `needsAction` | Meeting declined, tentative, or unanswered |

Only events passing all filters are processed.

---

## Jira Issue Key Detection

The script extracts the Jira issue key from the event title using regex. A correction table handles common typing variations:

**Examples of recognized titles:**
- `PROJ-1234 Backlog refinement` → `PROJ-1234`
- `PRJ 5678 - Daily` → `PROJ-5678`
- `P R O J: 999 Planning` → `PROJ-999`

If no valid key is found in the title, the event is logged to a **catch-all (bucket) issue** — making it easy to review and reassign later.

---

## Anti-Duplicate Mechanism (Idempotency)

Before registering a worklog, the script checks whether a record with the same 3 unique keys already exists in the Jira issue:

- `Calendar owner` — analyst email
- `Start time` — exact event start datetime
- `Title` — event name

If a match is found, the entry is skipped with a `[SKIPPED]` log. This makes the script **safe to rerun** without generating duplicates, even if the pipeline runs more than once in the same week.

---

## Worklog Structure

Each worklog registered in Jira includes a structured comment:

```
Calendar owner: analyst@company.com
Title: Event Name
Start: 10/03/2026 09:00
End: 10/03/2026 10:00
Organizer: organizer@company.com
Attendees: p1@company.com, p2@company.com
Description: Event description text
```

The `started` field is set to the exact event start time (preserving the original timezone), and `timeSpentSeconds` is calculated from the event duration (minimum 60 seconds).

---

## Tech Stack

- **Bitbucket Pipelines** — scheduled trigger + serverless runtime
- **Python 3.11** — integration logic
- **Google Calendar API v3** — read-only calendar access via Service Account
- **Jira REST API v2/v3** — worklog creation, deduplication check, deletion
- **openpyxl** — Excel-based worklog deletion support

---

## Project Structure

```
jira-google-calendar-sync/
├── integration_core.py         # Shared module — constants, filters, Jira session
├── main_integration.py         # Main script — runs automatically every week
├── retroactive_load.py         # Manual backfill for custom date ranges
├── dry_run.py                  # Test mode — no Jira calls, log only
├── delete_worklogs.py          # Delete worklogs from Excel list (supports --dry-run)
├── delete_worklogs_filter.py   # Interactive deletion by user/period via JQL
├── migrate_worklogs.py         # Migrate worklogs from bucket issue to correct issues
├── analysts.txt                # List of analyst emails to process (one per line)
├── requirements.txt
├── .gitignore                  # Ensures credentials.json is never committed
└── bitbucket-pipelines.yml
```

---

## Google Credentials (Service Account)

A Google Service Account is used to authenticate and impersonate analyst emails in Google Calendar.

- **Never committed** — stored as a Bitbucket repository variable, recreated by the pipeline at runtime
- Requires **domain-wide delegation** enabled in Google Workspace Admin
- Scope used: `https://www.googleapis.com/auth/calendar.readonly` (read-only)

The pipeline recreates the credentials file before executing:

```yaml
script:
  - printf '%s' "$GOOGLE_CREDENTIALS" > credentials.json
  - pip install -r requirements.txt
  - python main_integration.py
```

---

## Environment Variables

| Variable | Description | Secured |
|---|---|---|
| `JIRA_URL` | Jira base URL | No |
| `JIRA_EMAIL` | Service account email | No |
| `JIRA_API_TOKEN` | Jira API token | ✅ Yes |
| `GOOGLE_CREDENTIALS` | Full `credentials.json` content (single line) | ✅ Yes |

---

## Pipeline Configuration

### Automatic (weekly schedule)

```yaml
branches:
  main:
    - step:
        name: "Jira + Google Calendar Integration"
        script:
          - printf '%s' "$GOOGLE_CREDENTIALS" > credentials.json
          - pip install -r requirements.txt
          - python main_integration.py
```

Recommended cron: every Monday at 8am — `0 8 * * 1`

### Manual (retroactive backfill)

```yaml
custom:
  run-retroactive-load:
    - step:
        name: "Retroactive Worklog Load"
        script:
          - printf '%s' "$GOOGLE_CREDENTIALS" > credentials.json
          - pip install -r requirements.txt
          - python retroactive_load.py
```

To trigger: **Bitbucket → Pipelines → Run pipeline → `run-retroactive-load`**

---

## Utility Scripts

### Retroactive backfill
Edit the date range in `retroactive_load.py` and trigger the manual pipeline:

```python
START_DATE = "01/02/2026"
END_DATE   = "28/02/2026"
```

Supports up to **2,500 events** per analyst (vs. 1,000 in the weekly script).

### Dry run (test without Jira calls)
```bash
python dry_run.py
```
Events that would be logged appear as `[WOULD PROCESS]`, filtered ones as `[IGNORED]`.

### Delete worklogs via Excel
```bash
python delete_worklogs.py --dry-run   # Simulate
python delete_worklogs.py             # Execute (prompts for confirmation)
```

### Interactive deletion by user/period
```bash
python delete_worklogs_filter.py
```

---

## Log Messages

| Prefix | Meaning |
|---|---|
| `[SUCCESS]` | Worklog registered in Jira |
| `[SKIPPED]` | Worklog already exists — duplicate prevented |
| `[IGNORED]` | Event filtered (event type, vacation, all-day, private, declined, invalid project) |
| `[WOULD PROCESS]` | (dry_run.py) Event that would be sent to Jira |
| `[PROCESSING]` | Event accepted and being sent to Jira |
| `[WORKLOG ERROR]` | Jira API call failed |
| `[WARNING]` | Non-critical error — execution continues |
| `[FAILURE]` | Critical error for one analyst — analyst skipped, others continue |
| `[ERROR]` | Fatal configuration error — execution stopped |

---

## Adding a New Analyst

1. Add their corporate email to `analysts.txt` (one per line)
2. Ensure Google Workspace Admin has granted delegation access for this email to the Service Account
3. Commit and push — the next pipeline run will include the new analyst

---

## Dependencies

```
google-api-python-client==2.188.0
google-auth==2.48.0
google-auth-httplib2==0.3.0
requests==2.32.5
openpyxl==3.1.5
```
