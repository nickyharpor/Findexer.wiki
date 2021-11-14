Findora SQL CLI renders complex queries effectively. This page showcases some of the possibilities.

## How many transactions moved more than 100000000 FRA?

```
SELECT COUNT(*) FROM forge_tx WHERE value > 100000000000000000
```

