_We have configured Continuous Integration and Continuous Deployment in our project._

**Continuous Integration (CI)** is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.

**Continuous Deployment (CD)** is an extension of continuous integration, aiming at minimizing lead time, the time elapsed between development writing one new line of code and this new code being used by live users, in production.

**CI/CD Steps:**
***

* We have created the **Laravel Portal** as a develop branch under the [Spring 2017 - Laravel Portal](https://github.com/airavata-courses/spring17-laravel-portal)
* The Continuous Integration and Continuous Deployment tools used are Travis CI and Amazon AWS respectively, to deploy the changes made to the system.
* The develop branch has a .travis.yml provides build instructions with the S3 and CodeDeploy details and appspec.yml file provides the location of the before-install and install scripts. 
* before-install script contains installation steps of certain services that need to be installed on the instance in order to function effectively and install script contains the instructions to run the portal and docker containers.
* In order to trigger the Travis build, make a change to the Deploy.txt file under the develop branch.
* Once the build is successful, it will start CodeDeploy on Amazon AWS.
* The artifacts (zip file) containing the files and folders will be uploaded to the S3 bucket and deployed on to the EC2 instance.
* The three Laravel Portals will now run as containers on each of the spot instances from different regions.