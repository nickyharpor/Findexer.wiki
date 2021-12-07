This page provides solutions to some common problems with Findexer. 

## Network Reset

In case of a network reset, you issue the following command to delete the current index. Findexer will automatically start to re-index the network afterward.

```
curl -X DELETE "localhost:9200/<network>_*"
```

Don't forget to replace `<network>` in the above command. For example, if testnet has been reset, you should replace `<network>` with `testnet`.

## Un-install/Re-install Findexer

It's very easy to completely remove Findexer from your system. It will remove all indices and docker images. Simply go to Findexer directory and execute:

```
source remove.sh
```

You can install and run it again later just by issuing `source run.sh`.

## Disk Watermark Exceeded

By default, when your hard drive is almost full (at around %80), Elasticsearch tries to move data to other nodes. In case all your nodes are dockerized and are on the same machine, this data movement has no effect at all. Actually, it just congests everything. If you see something like "disk watermark exceeded" on the logs, you have used more than %80 of your disk space. You can change the limits like this:

```
curl -XPUT 'http://localhost:9200/_cluster/settings' -H 'Content-Type: application/json' -d '{
"transient" : {
"cluster.routing.allocation.disk.watermark.flood_stage" : "99%",
"cluster.routing.allocation.disk.watermark.high" : "98%",
"cluster.routing.allocation.disk.watermark.low" : "97%"
}
}'
```

