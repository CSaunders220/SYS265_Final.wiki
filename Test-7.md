# Container Installation

Because of permission and networking issues, we opted to not use docker-compose and a yaml and instead simply install the two boxes on docker manually so that we can dictate the network and port settings. Below are two commands, one to install a mediawiki image to docker and the other to install a mariadb image to docker. All passwords were omitted from this example and instead replaced with '{password}' These were the two commands used for the initialization of the two services on docker:

### MariaDB
```
docker run --name mariadb -e MYSQL_ROOT_PASSWORD={password} -e MYSQL_USER=mediawiki -e MYSQL_PASSWORD={password} -e MYSQL_DATABASE=mediawiki -v /mediawiki/mariadb:/var/lib/mysql --network host -d mariadb:latest
```
### Mediawiki

```
docker run --name mediawiki -p 8008:80 -e MYSQL_USER=mediawiki -e MYSQL_PASSWORD={password} -e MYSQL_DATABASE=mediawiki -v /mediawiki/images:/var/www/html/images --network host -d mediawiki:latest
```

Once these two services were up and running we used workstation 1 to then complete the setup of mediawiki from the web interface. Here we inputted the database server (docker-caw), the database name, the database user, and that user's password. These were the users and passwords that we gave as environment variables to docker in the commands above. 

Lastly, once this was all completed and the configurations had been made through the web configuration script, the file LocalSettings.php had to be copied from the workstation to the docker image. To dd that, we uploaded it to the github, pulled it to the docker ubuntu machine, and then used the command below to copy it to the docker image:
```
docker cp ./LocalSettings.php mediawiki:/vaw/www/html/LocalSettings.php
```

### Final Product

The screenshot below is the admin page for the new mediawiki called SYS-265-CAW as shown from workstation 1:

![image](https://github.com/user-attachments/assets/f9e8aeca-edd1-427c-9907-fe888f4196a1)
