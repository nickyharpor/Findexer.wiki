Findexer comes with REST API for easy integration into other platforms.

| Endpoint | Arguments | Methods | Description |
| ----------- | ----------- | ----------- | ----------- |
| `/status` | - | GET | Findexer status such as index progress |
| `/sql` | `query`, `network` (optional) | POST | Executes `query` and returns results as json |