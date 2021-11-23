Findexer comes pre-configured for a relatively modern hardware (i.e. SSD storage and min. 16 GB RAM). However, if you're up to run it on an old computer, you can still get it to work. It can work on mechanical HDDs and even less than 512 MB of RAM, but obviously it will be slower.

## findexer.options

The first thing you should change on an old machine is the heap size. Default is 4 GB for each Elasticsearch instance. Also, there are three instances of Elasticsearch by default. You may edit [findexer.options](https://github.com/nickyharpor/Findexer/blob/master/findexer.options) and lower the heap size. For example let's set it to 512 MB:

```
-Xms512m
-Xmx512m
```