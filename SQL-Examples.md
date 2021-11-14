Findora SQL CLI renders complex queries effectively. This page showcases some of the possibilities.

### How many transactions moved more than 100 million FRA?

```
SELECT COUNT(*) FROM forge_tx WHERE value > 100000000000000000
```

### What's the average gas price today?

```
SELECT AVG(gasPrice) FROM forge_tx WHERE timestamp > TODAY()
```
