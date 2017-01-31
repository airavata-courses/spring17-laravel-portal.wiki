# Project Theme 1: Load Balancing a Portal Server

_Welcome to the Wiki of the **Laravel Portal**_

Theme 1 concentrates on implementing _Load Balancing_ among multiple Laravel Portals across Amazon spot instances. We have used _HAProxy_ to provide a high availability load balancer and proxy server that spreads requests across multiple servers. _Memcached_ is used as a distributed memory caching system to manage sessions and secure the system. The version control mechanism used is _Git_ and we have made the portal easily deployable by implementing _Continuous Integration_ and _Continuous deployment_.

[[images/Theme1.jpg]]

_Note: Image from [Source](http://courses.airavata.org/slides/CS649-Spring17-Projects-Overview.pdf)_

**Some Objectives** ([see here](http://courses.airavata.org/projects.html))
- Load balance a Laravel Portal.
- Fail Over to other regions in Amazon.
- Use distributed cache for session and security management.
- Easily Deployable.
- Have a Build and make it IDE and Developer friendly
- Facilitate micro-feature releases

**How to update one common blog** ([see here] (http://courses.airavata.org/slides/CS649Spring2017-SubmittingProject1.pdf))

Blog Section 1: <your: username> Report (under a username)

Blog Section 2:	Point to a Wiki Entry for <Your> Code Submission

Blog Section 3:	<your> Git Commits

Blog Section 4:	<your> Discussions	on the Developer List

Blog Section 5:	Airavata Jiras Created

Blog Section 6:	Airavata Pull Requests
