Findexer comes with REST API for easy integration into other platforms.

## Summary

| Endpoint | Arguments | Methods | Description |
| ----------- | ----------- | ----------- | ----------- |
| `/status` | - | GET | Findexer status such as index progress |
| `/sql` | `query`, `network` (optional) | POST | Executes `query` and gives results as json |
| `/aio_search` | `query`, `size` (optional), `start` (optional), `network` (optional) | GET, POST | All-in-one blockchain search that finds anything anywhere |
| `/get_by_height` | `height`, `index` (optional), `network` (optional) | GET, POST | Retrieves the whole `index` entries at `height` |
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

   * `query`: SQL query

   * `network` (optional): Can be `mainnet`, `forge`, or `testnet`. Default network is `mainnet`. 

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

---

### `/aio_search`

* **Arguements**:

   * `query`: Any term or phrase as string.

   * `size` (optional): Number of results that will be returned. Default is `10`.

   * `start` (optional): Indicates which result is the starting point of results. Default is `0`.

   * `network` (optional): Can be `mainnet`, `forge`, or `testnet`. Default network is `mainnet`. 

* **HTTP Methods**: GET, POST

All-in-one search is useful when you have a hash or any other data, but you don't know where to search for it. It searches all the fields in the whole blockchain and returns all occurrences of your `query`. The optional parameters `size` and `start` work together similar to `LIMIT` and `OFFSET` in most SQLs. 

---

### `/get_by_height`

* **Arguements**:

   * `height`: The height of the block.

   * `index` (optional): Generally, it can be `flat`, `utxo`, or `web3`. _If network is `mainnet`, it can't be `web3`._ Default index is `flat`.

   * `network` (optional): Can be `mainnet`, `forge`, or `testnet`. Default network is `mainnet`. 

* **HTTP Methods**: GET, POST

Retrieves all information inside an `index` at the block height equal to parameter `height`.