For testing purposes you can create through Docker an instance of MariaDB similar to the ToolForge one.

1. [Setup Docker in your machine](https://www.docker.com/get-started)
1. In terminal `docker pull mariadb:10.0.36-xenial`
1. In terminal `docker run --name soweego-mariadb -p 3306:3306 -e MYSQL_ROOT_PASSWORD=dba -e MYSQL_DATABASE=soweego -d mariadb:10.0.36-xenial`

This setup requires you to access the DB using the `root` user.

**Further improvements**
1. Creating a container for the soweego command line
1. Creating a composer that runs the soweego container and the MariaDB one