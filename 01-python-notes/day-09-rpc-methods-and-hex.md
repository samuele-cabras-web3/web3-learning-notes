# Ethereum RPC Methods (`eth_blockNumber`, `eth_getBalance`) and Hex / Wei

## `eth_blockNumber` vs. `eth_getBalance`

- **What I learned:** `eth_blockNumber` is a gossip method that returns the most recent block number on the node, while `eth_getBalance` is a state method that returns the account balance at a given block height or tag.
- **`eth_blockNumber` params:** Takes an empty list (`[]`) because it does not need extra inputs to read the latest block height.
- **`eth_getBalance` params:** Takes a positional list with two items: `[address, block_tag]`, where `address` is a 20-byte hex account address and `block_tag` is typically `"latest"` (or `"earliest"`, `"pending"`, `"safe"`, `"finalized"`, or a hex block number).

## Hexadecimal Values and Wei Conversion

- **What I learned:** Ethereum JSON-RPC returns quantities (such as block numbers and balances) as `0x`-prefixed hexadecimal strings rather than plain base-10 numbers, and `eth_getBalance` returns the balance in **Wei** (the smallest unit of ETH).
- **`int(hex_value, 16)`:** Converts a hexadecimal string like `"0x19633d2"` into a standard Python integer.
- **Wei to ETH:** Because 1 ETH equals `10**18` Wei, you divide the integer Wei amount by `10**18` (or `1e18`) when displaying ETH, while keeping integer Wei for exact calculations.

## Small Example

```python
import requests

url = "https://ethereum-rpc.publicnode.com"

block_payload = {
    "jsonrpc": "2.0",
    "method": "eth_blockNumber",
    "params": [],
    "id": 1,
}
block_res = requests.post(url, json=block_payload, timeout=10.0)
block_res.raise_for_status()
latest_block = int(block_res.json()["result"], 16)

address = "0x00000000219ab540356cBB839Cbe05303d7705Fa"
balance_payload = {
    "jsonrpc": "2.0",
    "method": "eth_getBalance",
    "params": [address, "latest"],
    "id": 2,
}
balance_res = requests.post(url, json=balance_payload, timeout=10.0)
balance_res.raise_for_status()
balance_wei = int(balance_res.json()["result"], 16)
balance_eth = balance_wei / (10**18)

print("Latest block:", latest_block)
print("Balance (Wei):", balance_wei)
print("Balance (ETH):", balance_eth)