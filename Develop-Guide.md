# Develop Guide

Requirements: Ubuntu 14.04, python2, docker, Mysql, RabbitMQ

## Step 1: Running mysql and rabbitmq

```
docker run --name dev-mysql -e MYSQL_ROOT_PASSWORD=root123 -d daocloud.io/library/mysql:5
```

```
docker run -d --hostname my-rabbit --name dev-rabbit -e RABBITMQ_DEFAULT_USER=root -e RABBITMQ_DEFAULT_PASS=root daocloud.io/rabbitmq:3-management
```

## Step 2:

```
sudo apt-get install libmysqlclient-dev
```

```
sudo apt-get install python-dev
```

```
pip install -r requirements.txt
```

## Step 3: 

```
apt-get install mysql-server
```

## Step 4: 

```
modify worker_cfg.py eagle_cfg.py
```

## Step 5: 

```
python run server.py & worker.py
```
