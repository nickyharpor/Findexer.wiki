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

## Documentation

### `/status`

* **Arguements**: -
* **HTTP Methods**: GET

Returns a JSON which contains the indexing progress of each network.

#### Example response

```
{
   "forge_last_indexed_block": 132728,
   "mainnet_last_indexed_block": 177546,
   "testnet_last_indexed_block": 60696,
   "version": "0.1"
}
```

---

### `/sql`

* **Arguements**:
   `query`: SQL query
   `network` (optional): Can be `mainnet`, `forge`, or `testnet`. Default network is `mainnet`. 
* **HTTP Methods**: POST

Executes the query and returns the results in JSON format.

#### Example cURL request

```
curl --data "query=select utxo_block_height from mainnet_flat where utxo_last_commit_hash='F453B473537AF8CB9A3BD811B93A19790CD052E11953B6E0B1E522E9FC0ECA89'" "http://127.0.0.1:2021/sql"
```

#### Example response

```
{ 
 "response":
   { "columns": [
      { "name": "utxo_block_height", "type": "long" }
   ],
   "rows": [ [10] ]
   },
   "version":"0.1"
}
```