Findexer comes with REST API for easy integration into other platforms.

## Summary

| Endpoint | Arguments | Methods | Description |
| ----------- | ----------- | ----------- | ----------- |
| `/status` | - | GET | Findexer status such as index progress |
| `/sql` | `query`, `network` (optional) | POST | Executes `query` and gives results as json |
| `/aio_search` | `query`, `network` (optional) | GET, POST | All-in-one blockchain search that finds anything anywhere |
| `/get_by_height` | `index`, `height`, `network` (optional) | GET, POST | Retrieves all `index` data at `height` |