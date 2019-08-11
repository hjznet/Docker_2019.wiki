# Aim
Install other images for later potential usages.
## Tomcat
### Reference
https://www.runoob.com/docker/docker-install-tomcat.html  
This page aims to introducts us user to install [Tomcat](https://baike.baidu.com/item/tomcat/255751?fr=aladdin)  
### Notes
No problem.
## Python 
### Reference
https://www.runoob.com/docker/docker-install-python.html
### Notes
We can notice that this page is urging us to download python with define version 3.5. However, as most people think, us users mostly want the latest version to run on our machine. So we changed the codes as follows.  
`docker search python` We didn't change this instruction 'cause we need to list the images revelant with python.  
`docker pull python:3.5` NO! The tag after python must be changed into 'latest' or removed. So we finally typed these words.`docker pull python` or `docker pull python:latest`  
Then use `docker images python` to chevk up the repository circumstance.
## Redis
### Reference
https://www.runoob.com/docker/docker-install-redis.html
### Notes
The version is defined as well, so do as we said in the part of Python.  
## MongoDB
### Reference
https://www.runoob.com/docker/docker-install-mongodb.html
### Notes
The version is default.  
`docker pull mongo`  
But there comes problem when we want to set up MongoDB.  
`docker run -it mongo mongo --host 127.0.0.1`  
The error message said that our permission was denied. So I changed the host ID.  
`docker run -it mongo mongo --host 192.xxx.0.x`(which is my machine location)  
The error message said that our connection timed out. So I looked for help and the solutions are listed as follows.
1.Go into Docker `docker exec -it mongo bash`, succeeded.  
2.Set up mongo and access it, `mongo`, and then enter MongoBD.
3.You can use it now.
## Apache
### Reference
https://www.runoob.com/docker/docker-install-apache.html
### Notes
We should notice that _install apache_ is not the instruction but the aim, so the instruction actually is `docker search httpd`.  
We can't visit httpd via browser, because we didn't set an address to visit it. So we tried 127.0.0.1(the localhost address).