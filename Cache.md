*PATHFINDER* stores some cached data (*SQL* query results, *key => value* cache data) in `tmp/cache/`directory. 
This is fine for *smaller* installations (~ 50 active users). This is the default configuration.

For larger installations **or** better performance I recommend a *in memory cache* backend like *Redis*.

***



#### [Redis](https://redis.io/) setup [optional]