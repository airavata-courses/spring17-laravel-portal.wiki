Laravel is an open source PHP web framework used for the development of web applications following the MVC or model–view–controller architectural pattern.

To build the initial infrastructure of running at least two replica of web application as individual instances. For this two approaches are considered till now - 
 - Directly setting up the `php artisan serve Laravel development server` and run initial experiments on it
 - Extending it to run inside docker containers so as to have fully automated CI/CD considering the approach of using spot instances.