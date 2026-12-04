# Ajour Public API recipes

Every example reads the key from `AJOUR_API_KEY`. Never print the key.

## Daily turnover to CSV

```bash
curl -s "https://api.ajour.dk/v1/sales/breakdown?groupBy=day&from=2026-11-01&to=2026-11-30" \
  -H "Authorization: Bearer $AJOUR_API_KEY" \
  | jq -r '["date","turnover_dkk"], (.rows[] | [.key, .turnover]) | @csv' \
  > turnover.csv
```

```python
import csv, os, requests

response = requests.get(
    "https://api.ajour.dk/v1/sales/breakdown",
    params={"groupBy": "day", "from": "2026-11-01", "to": "2026-11-30"},
    headers={"Authorization": f"Bearer {os.environ['AJOUR_API_KEY']}"},
    timeout=60,
)
response.raise_for_status()

with open("turnover.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["date", "turnover_dkk"])
    for row in response.json()["rows"]:
        writer.writerow([row["key"], row["turnover"]])
```

## Retry on 429

```python
import time, requests

def get(url, **kwargs):
    while True:
        response = requests.get(url, timeout=60, **kwargs)
        if response.status_code != 429:
            response.raise_for_status()
            return response
        time.sleep(int(response.headers.get("Retry-After", "5")))
```

## Copy all sales lines every night

Before each run, note the current time (UTC). Pass the time you noted at the start of the last run, minus 10 minutes, as `syncedSince`, ask for the last few days with `from` and `to`, and follow `nextCursor`. Save each line by `id`: a corrected line comes again with a new `syncedAt` and replaces the old one. A correction can remove a line, so read the whole period again now and then.

```python
import os, requests

API = "https://api.ajour.dk/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['AJOUR_API_KEY']}"}

def fetch_new_lines(from_date, to_date, synced_since):
    params = {"from": from_date, "to": to_date, "syncedSince": synced_since, "limit": 1000}
    while True:
        page = requests.get(f"{API}/sales", params=params, headers=HEADERS, timeout=60)
        page.raise_for_status()
        body = page.json()
        yield from body["data"]
        if not body["nextCursor"]:
            break
        params["cursor"] = body["nextCursor"]
```

## Download a report

```bash
curl "https://api.ajour.dk/v1/reports/total-sales?from=2026-11-01&to=2026-11-30&format=xlsx" \
  -H "Authorization: Bearer $AJOUR_API_KEY" \
  -o total-sales.xlsx
```

## Power BI or Excel (Power Query)

```text
let
    ApiKey = "<paste the key in a Power BI parameter, not in shared files>",
    Response = Json.Document(
        Web.Contents(
            "https://api.ajour.dk/v1/sales/breakdown",
            [
                Query = [groupBy = "location", from = "2026-11-01", to = "2026-11-30"],
                Headers = [Authorization = "Bearer " & ApiKey]
            ]
        )
    ),
    Rows = Table.FromRecords(Response[rows])
in
    Rows
```

Choose **Anonymous** when Power BI asks how to connect; the key is in the header.
