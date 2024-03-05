Welcome to the mall4 wiki!

# 服务启动

## 启动 nacos 
`docker run -d --name nacos -p 8848:8848 -p 9848:9848 -p 9849:9849 --privileged=true --restart=always -e JVM_XMS=256m -e JVM_XMX=256m -e MODE=standalone -e PREFER_HOST_MODE=root -v /mydata/nacos/logs:/home/nacos/logs -v /mydata/nacos/init.d/custom.properties:/home/nacos/init.d/custom.properties nacos/nacos-server:2.0.3`

## 注册多个微服务

## 启动 mysql
先找到dockerfile目录 `/mydata/docker/dockerfile` 下执行
`docker build -t my-mysql .`

`docker run -d -p 3306:3306 --privileged=true -v /mydata/mysql/log:/var/log/mysql -v /mydata/mysql/data:/var/lib/mysql -v /mydata/mysql/conf:/etc/mysql/conf.d -e MYSQL_ROOT_PASSWORD=xxxx --name mysql mysql:5.7`


## 启动 redis
`docker run -p 6379:6379 --name redis -v /mydata/redis/redis.conf:/etc/redis/redis.conf  -v /mydata/redis/data:/data -d redis redis-server /etc/redis/redis.conf --appendonly yes`


# SQL初始化
[github](https://github.com/FermHan/gulimall/tree/main/sql%E6%96%87%E4%BB%B6)

# 逆向工程

