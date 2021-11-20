Findexer comes with REST API for easy integration into other platforms.

## Summary

| Endpoint | Arguments | Methods | Description |
| ----------- | ----------- | ----------- | ----------- |
| `/status` | - | GET | Findexer status such as index progress |
| `/sql` | `query`, `network` (optional) | POST | Executes `query` and gives results as json |
| `/aio_search` | `query`, `size` (optional), `start` (optional), `network` (optional) | GET, POST | All-in-one blockchain search that finds anything anywhere |
| `/get_by_height` | `index`, `height`, `network` (optional) | GET, POST | Retrieves the whole `index` entries at `height` |
| `/evm_tx_by_hash` | `hash`, `network` | GET, POST | Finds an EVM transaction by `hash` |
| `/utxo_by_proposer` | `proposer`, `size` (optional), `start` (optional), `network` (optional) | GET, POST | Finds all blocks proposed by `proposer` |
| `/top_proposers` | `num` (optional), `network` (optional) | GET, POST | Finds top proposers |