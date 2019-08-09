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
## Docker Install Nginx
### Reference
https://www.runoob.com/docker/docker-install-nginx.html
### Notes
`docker search nginx`  
NAME | DESCRIPTION | STARS | OFFICIAL | AUTOMATED  
 - | - | - | - | -  
nginx | Official build of Nginx. | 3260 | [OK]         
jwilder/nginx-proxy |      Automated Nginx reverse proxy for docker c...  | 674         |         [OK]  
richarvey/nginx-php-fpm |  Container running Nginx + PHP-FPM capable ...  | 207              |    [OK]  
million12/nginx-php  |     Nginx + PHP-FPM 5.5, 5.6, 7.0 (NG), CentOS...   67                   [OK]  
maxexcloo/nginx-php       Docker framework container with Nginx and ...   57                   [OK]  
...  

`docker pull nginx`  
`docker images nginx`  
REPOSITORY       |   TAG   |              IMAGE ID         |   CREATED           |  SIZE  
 - | - | - | - | -
nginx       |        latest       |       555bbd91e13c  |      3 days ago      |    182.8 MB  

`docker run --name nginx -p 8081:80 -d nginx`  
`mkdir -p ~/nginx/www ~/nginx/logs ~/nginx/conf`  
And sometimes we mount it as follows.  
> -v ~/nginx/www:/usr/share/nginx/html -v ~/nginx/conf/nginx.conf:/etc/nginx/nginx.conf -v ~/nginx/logs:/var/log/nginx  

`cd ~/nginx/www`  
`vim index.html`  
> <!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>菜鸟教程(runoob.com)</title>
</head>
<body>
    <h1>我的第一个标题</h1>
    <p>我的第一个段落。</p>
</body>
</html>  

In the instructions above, there are 2 things I paid attention to, the -v argument and -p argument.  
As I said before and we can see in the mamual page or `docker --help` page, attaching -v to the instruction line is to mount someting to container, attaching -p is to assigh the port.  
Especailly the latter one, actually, we can assigh other ports.  
1. We can open 808* as virtual ports;  
2. We can mkdir in 8080.  