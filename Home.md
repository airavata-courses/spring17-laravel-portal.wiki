# Project Theme 1: Load Balancing a Portal Server

_Welcome to the Wiki of the **Laravel Portal**_

Theme 1 concentrates on implementing _Load Balancing_ among multiple Laravel Portals across Amazon spot instances. We have used _HAProxy_ to provide a high availability load balancer and proxy server that spreads requests across multiple servers. _Memcached_ is used as a distributed memory caching system to manage sessions and secure the system. The version control mechanism used is _Git_ and we have made the portal easily deployable by implementing _Continuous Integration_ and _Continuous deployment_.

[[images/Theme1.jpg]]

_Note: Image from [Source](http://courses.airavata.org/slides/CS649-Spring17-Projects-Overview.pdf)_

**Some Objectives** ([see here](http://courses.airavata.org/projects.html))
- [Load balance a Laravel Portal] (https://github.com/airavata-courses/spring17-laravel-portal/wiki/Load-Balancing-&-Service-Discovery).
- [Fail Over to other regions in Amazon] (https://github.com/airavata-courses/spring17-laravel-portal/wiki/Load-Balancing-&-Service-Discovery).
- [Use distributed cache for session and security management](https://github.com/airavata-courses/spring17-laravel-portal/wiki/Distributed-Caching).
- [Have a Build and make it IDE and Developer friendly](https://github.com/airavata-courses/spring17-laravel-portal/wiki/PHP-Framework---Laravel-Portal)
- [Facilitate micro-feature releases](https://github.com/airavata-courses/spring17-laravel-portal/wiki/CI-CD-Instructions)
- [Easily Deployable](https://github.com/airavata-courses/spring17-laravel-portal/wiki/CI-CD-Instructions).

