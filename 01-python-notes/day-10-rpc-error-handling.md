# RPC Error Handling (`error` Object, HTTP Status, and Safe Parsing)

## Handling JSON-RPC and Network Errors

- **What I learned:** A JSON-RPC 2.0 response usually returns `"result"` on success, or an `"error"` object (`"code"`, `"message"`, and optional `"data"`) when the node rejects the request, alongside possible HTTP or network failures.
- **HTTP & network guard:** Use `try ... except` around `requests.post(...)` and `res.raise_for_status()` so timeouts, connection issues, or bad HTTP status codes fail cleanly instead of crashing later.
- **JSON-RPC `"error"` check:** Check if `"error" in data` before reading `data["result"]` so you surface the node's error code and message instead of hitting a `KeyError` or converting invalid data.

## Small Example

```python
import requests

url = "https://ethereum-rpc.publicnode.com"

payload = {
    "jsonrpc": "2.0",
    "method": "eth_blockNumber",
    "params": [],
    "id": 1,
}

try:
    res = requests.post(url, json=payload, timeout=10.0)
    res.raise_for_status()
    data = res.json()
except requests.exceptions.RequestException as exc:
    raise RuntimeError(f"Network/HTTP error: {exc}") from exc
except ValueError as exc:
    raise RuntimeError("Invalid JSON response") from exc

if "error" in data:
    err = data["error"]
    raise RuntimeError(f"RPC error {err.get('code')}: {err.get('message')}")

latest_block = int(data["result"], 16)
print("Latest block:", latest_block)
