```
Mayank Jaglan (mjaglan)
```

# Problem Statement: 
We need a way to provide single logical view (and state) for session and security management using caching for the web applications.

# Possible Solutions:
In order to maintain single state of app data and web session data the approach of utilizing distributed cache system is preferred. It is an extension of the traditional concept of cache used on a single machine. A distributed cache system may span multiple servers.

For enabling this feature for [Laravel web app framework](https://laravel.com/), there are two out of the box solutions available, and there is also facility for adding your own custom cache driver - 

Feature | Options
------- | -------
Distributed Cache | [Memcached](https://memcached.org/), [Redis](https://redis.io/), [Custom Cache Drivers](https://laravel.com/docs/5.4/cache#adding-custom-cache-drivers)
[//]: # (Database Cache | [MySQL Cache Driver](http://laravel-recipes.com/recipes/38/setting-up-the-database-cache-driver))

# Solution Evaluations:  
## Memcached
Memcached is an in-memory key-value store for small chunks of arbitrary data (strings, objects) from results of database calls, API calls, or page rendering. It is free & open source, high-performance, distributed memory object caching system, generic in nature, but intended for use in speeding up dynamic web applications by alleviating database load.

For using the Memcached cache requires the Memcached PECL package is installed. For configuring memcached, edit ```app/config/cache.php``` and change the driver to ```memcached```. And for adding multiple memcached servers, use [Memcached::addServers()](http://php.net/manual/en/memcached.addserver.php) as the update then happens only once. This is an example code snippet - 

```php
<?php
$m = new Memcached();

/* Add 2 servers, so that the second one
   is twice as likely to be selected. */
$m->addServer('mem1.domain.com', 11211, 33);
$m->addServer('mem2.domain.com', 11211, 67);
?>
```



```Memcached Pros```
- Low complexity
- Simple to configure
- Few command macros == simple to master
- Atomic increment and decrement
- Simple to cluster -- uses a hashing algorithm at the client to find keys in a cluster
- Can withstand a member dying
- Many years in production


```Memcached Cons```
- Doesn't do anything besides be an in-memory key/value store
- Caches sharded by client do not scale across AWS zones
- Unbalanced memcached clusters require a full system restart
- Adding a member to the pool requires reconfiguring and rebooting the client

  
## Redis
It is an open source, in-memory data structure store, used as a database, cache and message broker. It supports data structures such as strings, hashes, lists, sets, sorted sets with range queries, bitmaps, hyperloglogs and geospatial indexes with radius queries. Redis has built-in replication, Lua scripting, LRU eviction, transactions and different levels of on-disk persistence, and provides high availability via Redis Sentinel and automatic partitioning with Redis Cluster.

For using Redis with Laravel, install the ```predis/predis package via Composer```. A typical cluster of Redis servers has configuration like this - 
```php
'redis' => [

    'client' => 'predis',

    'options' => [
        'cluster' => 'redis',
    ],

    'clusters' => [
        'default' => [
            [
                'host' => env('REDIS_HOST', 'localhost'),
                'password' => env('REDIS_PASSWORD', null),
                'port' => env('REDIS_PORT', 6379),
                'database' => 0,
            ],
        ],
    ],

],
```


The other way is using ```PhpRedis PHP extension via PECL``` and then configuring [Redis configuration](https://laravel.com/docs/5.4/redis) for your application in the ```config/database.php``` configuration file. Within this file, there is a redis array containing the Redis servers utilized by your application:
```php
'redis' => [

    'client' => 'phpredis',

    // Rest of Redis configuration...
],
```


```Redis Pros```
- Can store data in a variety of data structures: list, array, sets and sorted sets
- Pipelining Multiple commands at once
- Blocking reads -- will sit and wait until another process writes data to the cache
- Mass insertion of data to prime a cache
- Partitions data across multiple redis instances
- Can back data to disk

```Redis Cons```
- Can be complex to configure -- requires consideration of data size to configure well
- SENTINEL, the automated failover which promotes a slave to master, is perpetually on the redis unstable branch
- Master-slave architecture means if the master wipes out, and SENTINEL doesn't work, the system is sad
- May require Redis server administration for monitoring, partitioning and balancing



## Custom Cache Drivers
This feature defines a set of interfaces that are required to extend and implement for adding a driver interface, and registering a driver. We intend to try ElastiCache for this experiment. Based on investigating the example of integrating MongoDB as cache DB and an already available source (but having open issues) for integrating [ElastiCache for Laravel](https://github.com/atyagi/elasticache-laravel) as cache system, it is realised there is too much complexity in implementing custom drivers in order to achieve full benefits of custom caching system. As of now this does not look like worth the effort considering feature rich Redis system for large scale and high traffic web apps.

# Conclusion
We've tried integrating Laravel with Memcached and Redis because they are supported out of the box. We also investigated about integrating other type of cache system. It is realized Redis system is a better choice for large scale and high traffic web apps. Redis has wide selection of data structures to store desired data. This brings efficiency boost for specific application scenarios where you do not require to wrap and unwrap objects in cache. The cache management of redis uses data eviction policy to make space for new data by deleting old data from memory, in contrast to Memcached's policy of LRU replacement approach. There were other side benefits of using redis like - Memcached limits key names to 250 bytes and works with plain strings only, Redis allows key names and values to be as large as 512MB each, and they are binary safe. On the other side, if the web application is meant to be simple and requires quick implementation, using Memcached is not harm and works best for this situation considering the infrastructure cost and time investment.
  
# Associated Github issues  
- [Distributed Caching for Laravel portal](https://github.com/airavata-courses/spring17-laravel-portal/issues/5)

# Associated Discussions  
[Developer Mailing List: UI Portal - Load Balancing & High availability](https://lists.apache.org/thread.html/9920eb158bbcf8285472a1b86c689d3d0797d44cba9c3ec0021ad1b5@%3Cdev.airavata.apache.org%3E)


# References
- [laradock](https://github.com/laradock/laradock)
- [laravel-dockerized](https://github.com/francescomalatesta/laravel-dockerized)
- [eboraas/laravel](https://hub.docker.com/r/eboraas/laravel/)
[//]: # (Memcached VS Redis | http://www.bigdatalittlegeek.com/blog/2014/3/25/memcached-vs-redis)