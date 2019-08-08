# Aim
Set up, configure, deploy Nginx+PHP
## Reference
https://www.runoob.com/docker/docker-install-php.html
## Preparations
Already pull Nginx & PHP from docker instruciton or www.docker.hub.com, and we can make them run without any problem.
## Practice
We found some mistakes when we want to make the index.php show in front of our sight.  
The course didn't explain why but only put the output at the screen, that runs php at first then comes to nginx. I can't find logics in the process, so I tired to change their order, which means I tried to run nginx at first and then php. However, beyond my expectation, I failed.  
1.`docker run --name nginx -p 8083:80 -d nginx --link php`  
2.`docker run --name php -d php:fpm`  
and check up if they have already been set up.  
`docker ps`  
We could find out these two containers running well at that time, but we cannot neglect the error message from docker when we were operating 1.  
The error message said that there's no container php. Because when we set up nginx and run a nginx container, the php container didn't exist. So we should have php set up at first.  
Also, we want to open index.php, nginx can't explain that file so it choose to download it not to show it as a site.  
As a result, I followed the instructions on runoob.com closely and succeeded.  
Now, we can try to open the index.php file on the Internet.  
We open a new page and type"127.0.0.1:8083/" and we can see the nginx page shown. Then"127.0.0.1/index.php", we can see the thorough messages of php on that page.  
## Correction
And there are also some mistakes in codes, which hinder us to get that page successfully.  
Delete `--link xx`in codes, we don't need to link the later container to the former one.  
There's no problem with `docker run --name xx -d php`, but I failed to open 127.0.0.1:8083/index.php in browser. I only managed to open 127.0.0.1:8083/index.html. That's because of Nginx can't explain the php codes in index.php, so it consider the file only a file, not a file can be run.  