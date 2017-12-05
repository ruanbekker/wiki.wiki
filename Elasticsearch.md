Elasticsearch Wiki Page

## Performance:

### IO Performance:
- [Read Performance](https://www.elastic.co/guide/en/elasticsearch/reference/master/tune-for-search-speed.html)

Perform best in terms of search performance? 

- Fewer shards per node in total will perform better. 

> "The reason for that is that it gives a greater share of the available filesystem cache to each shard, and the **filesystem cache is probably Elasticsearch’s number 1 performance factor**. 
> At the same time, beware that a setup that does not have replicas is subject to failure in case of a single node failure, so there is a trade-off between throughput and availability."


- [Write Performance](https://www.elastic.co/guide/en/elasticsearch/reference/master/tune-for-indexing-speed.html)