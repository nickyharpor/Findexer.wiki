**Findexer comes pre-configured, and you probably don't need to change anything.** The configuration is suitable for a relatively modern hardware (i.e. SSD storage and min. 16 GB RAM). However, if you're up to run it on an old computer, you can still get it to work. It can work on mechanical HDDs and even less than 512 MB of RAM, but obviously it will be slower.

## findexer.options

The first thing you should change on an old machine is the heap size. Default is 4 GB for each Elasticsearch instance. Also, there are three instances of Elasticsearch by default. You may edit [findexer.options](https://github.com/nickyharpor/Findexer/blob/master/findexer.options) and lower the heap size. It's recommended to change both `-Xms` and `-Xmx` to a same number. For example let's set it to 512 MB:

```
-Xms512m
-Xmx512m
```

## docker-compose.yml

By default, Findexer fires up three Elasticsearch docker instances. However, only one instance still works fine. You can edit [docker-compose.yml](https://github.com/nickyharpor/Findexer/blob/master/docker-compose.yml) and remove the other two instances. Needless to say, you may also add more instances. You can also change port numbers and set different volume paths. Additionally, you may want to add `server.publicBaseUrl` for Kibana as extra configuration, so that you don't get a notification about it.

## conf.py

Findexer parameters can be set in [conf.py](https://github.com/nickyharpor/Findexer/blob/master/conf.py). Mainly, you can set Findora's network names and URLs. Probably, the most common use case of this is when you have a local full node, and you want to speed things up, so instead of connecting to a public node, you connect to your own local node.