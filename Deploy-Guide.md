# Deploy Guide

Requirements: Ubuntu 14.04, python2, docker, Mysql, RabbitMQ

## Step 0: Installing docker engine

reference official install [guide](https://docs.docker.com/engine/installation/)
## Step 1: Running mysql and rabbitmq

```
docker run --name dev-mysql -e MYSQL_ROOT_PASSWORD=root123 -p 3306:3306 -d daocloud.io/library/mysql:5.5
```

```
docker run -d --hostname my-rabbit --name dev-rabbit -e RABBITMQ_DEFAULT_USER=root -e RABBITMQ_DEFAULT_PASS=root -p 5672:5672 -p 15672:15672 daocloud.io/rabbitmq:3-management
```

## Step 2: Install python dependencies

```
sudo apt-get install mysql-client libmysqlclient-dev
```

```
sudo apt-get install python-dev
```

```
pip install virtualenv
virtualenv venv
. venv/bin/activate
pip install -r requirements.txt
```
## Step 3: Import databases

```
mysql -h $( docker inspect dev-mysql| grep IPAddress\"| head -1|awk -F\" '{print $4}') -uroot -proot123 < ./schema.sql
```

## Step 4: Modify configure files

```
vim worker_cfg.py
vim eagle_cfg.py
```

## Step 5: Create docker imgae

```
cd images
docker build -t eagle-ubuntu .
```


## Step 6: Run eagle

```
source ./env.sh
python runserver.py 
python worker/worker.py
```
