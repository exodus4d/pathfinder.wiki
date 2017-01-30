*PATHFINDER* stores some cached data (*SQL* query results, *key => value* cache data) in `tmp/cache/`directory. 
This is fine for *smaller* installations (~ 50 active users). This is the default configuration.

For larger installations **or** better performance I recommend a *in memory cache* backend like *Redis*.

***

![Redis](http://i.imgur.com/c3ax3vu.png)

#### [Redis](https://redis.io/) setup [optional]

- Install *Redis* server -> https://redis.io/topics/quickstart
- Setup *Redis* as an **LRU (Least recently used)** cache -> https://redis.io/topics/lru-cache