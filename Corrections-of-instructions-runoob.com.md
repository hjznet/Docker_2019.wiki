# Aim
Although the structure and instructions of runoob.com are useful and did me great favor, I found some mistakes, something out-of-date or not fit my OS, which means I should do some patches.
## CentOS7.0 Docker Install
### Reference
https://www.runoob.com/docker/centos-docker-install.html
### Notes
I didn't follow this course to install my Docker, so I just scaned the passage and moved on. As a result, I left something behind.  
I didn't notice that we can accurate the images, so when we use them or do some other operations we don't need to wait that long.  
## Docker Container Usage
### Reference
https://www.runoob.com/docker/docker-container-usage.html
### Notes
I tried `docker build xxx`, the method to create one's own containers via dockerfile, but I failed.  
So the more suitable way is to use these containers from docker hub. These codes are open to the universe. There's no need for me, a new user to create any of these using.  
We can find them via`docker search xxx` or go to www.docker.hub.com and search xxx on that website.  
## Docker Container Connection
### Reference
https://www.runoob.com/docker/docker-container-connection.html
### Notes
--link (from website)  
--name: name a new container not it default name.  
But there's a problem when I use --name at the second or third or more later time. For instance, when I want to open MYSQL, I used `docker run --name mysql -d mysql:latest`. The error message said that the name /mysql has already be used by container(followed with containerID). The solutions to this error are to change the later name in shell instrution into another one which haven't been used yet, or stop the container and rm it and then we have no need to change the container's name.