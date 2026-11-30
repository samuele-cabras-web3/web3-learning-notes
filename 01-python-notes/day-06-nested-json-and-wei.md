# Python Data Handling & Web3 Formatting Notes

## 2026-11-28 — Nested JSON Slicing & Wei Conversion

* **What I learned:** How to navigate multi-level JSON structures, limit loop iterations with slicing, and convert blockchain units (Wei to ETH).
* **Nested JSON:** Accessing dictionaries inside lists returned by real-world APIs (e.g., `data["result"][0]["value"]`).
* **List Slicing (`[:n]`):** Extracting only the first `n` items from a list without looping through the entire payload.
* **Wei to ETH:** Ethereum APIs return amounts as strings in **Wei** (the smallest unit). `1 \ETH = 10**18 Wei`. Always cast to `int()` before dividing.

### Safe JSON Navigation & Slicing

* **`.get(key, default)`:** Safely retrieves a value from a dictionary without raising a `KeyError` if a field is missing.
* **Slicing:** `items[:5]` limits a loop to the first 5 elements of a list.

```python
# Ask and validate Ethereum address
address = input("Enter Ethereum address: ").strip()
if not address.startswith("0x") or len(address) != 42:
    raise ValueError("Invalid Ethereum address format.")


response_data = {
    "status": "1",
    "result": [
    {"from": "0xabc...", "value": "1500000000000000000", "isError": "0"},
    {"from": "0xdef...", "value": "250000000000000000", "isError": "1"}
    ]
}

raw_result = response_data.get("result")
transactions = raw_result if isinstance(raw_result, list) else []

for tx in transactions[:5]:
    sender = tx.get("from", "Unknown")
    status = "Success" if tx.get("isError") == "0" else "Failed"
```

### Converting Wei to ETH

* **Why strings?** JSON uses strings for huge integers to prevent precision loss across different programming languages.
* **Formatting:** Use f-strings with `:.4f` to display clean decimal places instead of scientific notation.

```python
wei_str = "1500000000000000000"
eth_value = int(wei_str) / (10 ** 18)

print(f"Amount: {eth_value:.4f} ETH") # Output: Amount: 1.5000 ETH
```