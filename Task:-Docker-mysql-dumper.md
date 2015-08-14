## Docker-mysql-dumper
This task use the docker image indigen/mysql-dumper to backup mysql database on docker container.
For more informaton on mysql-dumper [click here](https://hub.docker.com/r/indigen/mysql-dumper/)

**Be carefull this task write temporary file before sending them on storage**

#### options:
  + **DOCKER_SOCKET**: *(optional)* (default: "/var/run/docker.sock")  
The docker server socket
  + **TMP_DIR**: *(optional)* (default: "/tmp")  
The base directory under with temp file will be created using the `mktemp` command. Make sure this directory have enough space to store a gzip version of your database.

#### Exemple:
```bash
IB_TASK_dockerMysql_TYPE="docker-mysql-dumper"
IB_TASK_dockerMysql_DOCKER_SOCKET="/var/run/docker.sock"
IB_TASK_dockerMysql_TMP_DIR="/tmp"
IB_TASK_dockerMysql_STORAGE="myStorage"
```