# Python Data Handling & Web3 Formatting Notes

## 2026-11-29 — Unix Timestamps & Datetime Formatting

* **What I learned:** How blockchains store time using Unix timestamps and how to convert them into human-readable dates with Python's built-in `datetime` module.
* **Unix Timestamp:** An integer (often sent as a string in JSON) representing the total seconds elapsed since January 1, 1970 (UTC).
* **Why `datetime` instead of `time`:** While `time` is ideal for delays (`time.sleep()`), `datetime` provides object-oriented methods to parse and format calendar dates.

### Key Methods (`datetime` Module)

* **`datetime.fromtimestamp(ts, tz=timezone.utc)`:** Converts a numeric Unix timestamp into a Python `datetime` object in standard UTC time (recommended over local system time for blockchain data).
* **`.strftime(format)`:** Converts a `datetime` object into a custom formatted string.
* **Common Format Codes:** `%Y` (4-digit year), `%m` (month 01–12), `%d` (day 01–31), `%H` (hour 00–23), `%M` (minute 00–59), `%S` (second 00–59).

```python
from datetime import datetime, timezone

timestamp_str = "1732824000"

# Always cast the JSON string to int() first and specify UTC timezone
dt_object = datetime.fromtimestamp(int(timestamp_str), tz=timezone.utc)
readable_date = dt_object.strftime("%Y-%m-%d %H:%M:%S")

print(f"Transaction Date: {readable_date}")
```
