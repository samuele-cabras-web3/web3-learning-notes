# Python HTTP POST & JSON-RPC Notes

## HTTP POST vs. GET

- **What I learned:** How `POST` requests differ from `GET` requests when sending data to a server or blockchain node.
- **`GET` requests:** Mainly used to fetch or read data, often passing parameters in the URL query string.
- **`POST` requests:** Used to send structured data inside the request body (`json=` in `requests.post`), usually with `Content-Type: application/json`.

## JSON-RPC 2.0 Payload Structure

- **What I learned:** Ethereum nodes communicate using JSON-RPC 2.0 payloads sent via `POST` instead of REST query parameters.
- **`jsonrpc`:** Protocol version string, normally `"2.0"`.
- **`method`:** Name of the RPC method to execute on the node.
- **`params`:** List of parameters required by the method (`[]` when no parameters are needed).
- **`id`:** Request identifier (such as `1`) used to match requests and responses.

## Sending a POST Request with `requests`

- **What I learned:** How `requests.post` sends a Python dictionary as a JSON body with a timeout.
- **`json=payload`:** Automatically serializes the dictionary to JSON and sets the JSON content type header.
- **`timeout=...`:** Prevents the program from hanging indefinitely if the node is slow or unreachable.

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

response = requests.post(url, json=payload, timeout=10.0)
response.raise_for_status()
print(response.json())