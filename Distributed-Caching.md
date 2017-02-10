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

  
## Redis

  
## Custom Cache Drivers

  
# Conclusion:  

  
# Associated Github issues  
- [Distributed Caching for Laravel portal](https://github.com/airavata-courses/spring17-laravel-portal/issues/5)

# Associated Discussions  
[Developer Mailing List: UI Portal - Load Balancing & High availability](https://lists.apache.org/thread.html/9920eb158bbcf8285472a1b86c689d3d0797d44cba9c3ec0021ad1b5@%3Cdev.airavata.apache.org%3E)


# References
- [laradock](https://github.com/laradock/laradock)
- [laravel-dockerized](https://github.com/francescomalatesta/laravel-dockerized)