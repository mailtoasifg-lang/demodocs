# Team usage summary

`team_usage.py` reads a list of usage events and reports, for each ISO week and team, the number of active users and the total number of actions.

## Requirements

- Python 3.

## Usage

```
python team_usage.py <events> [--output <file>]
```

| Argument | Required | Description |
|---|---|---|
| `events` | Yes | JSON file containing a list of usage events. |
| `--output` | No | Destination file. Defaults to `team_usage.json`. The file is overwritten. |

### Example

```
python team_usage.py events.json --output usage.json
```

## Input

The input file is a JSON list. Each event must have these fields:

| Field | Description |
|---|---|
| `team` | Team name. |
| `user` | User identifier. |
| `timestamp` | ISO 8601 timestamp, parseable by Python's `datetime.fromisoformat`. |

Example:

```json
[
  {"team": "Platform", "user": "alice", "timestamp": "2026-12-21T09:15:00"},
  {"team": "Platform", "user": "bob", "timestamp": "2026-12-22T14:02:00"}
]
```

## Output

The output file is a JSON list with one row per week and team, sorted by week and then by team:

| Field | Description |
|---|---|
| `week` | ISO week label, for example `2026-W52`. |
| `team` | Team name. |
| `active_users` | Number of distinct users with at least one event in that week. |
| `total_actions` | Number of events in that week. |

Example:

```json
[
  {
    "week": "2026-W52",
    "team": "Platform",
    "active_users": 2,
    "total_actions": 2
  }
]
```

After a successful run, the tool prints the number of summary rows written.
