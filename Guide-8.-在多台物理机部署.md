### 部署在多台物理机
> 部署在多个物理机，在拥有公共服务后会非常简单，只需安装容器发现服务即可在这台物理机上随意运行自己的服务容器，他们将都会被自动注册到中心，并在集群中提供服务。

#### 机器A
> 内网地址 `172.17.0.3`

> docker0 `172.18.0.1`


#### 机器B
> 内网地址 `172.17.0.6`

> docker0 `172.18.0.1`
```shell
# 推荐在本地搭建一个 nsqd
docker pull docker.io/nsqio/nsq:v1.2.0

docker run --name nsqd -p 4150:4150 -p 4151:4151 -d docker.io/nsqio/nsq:v1.2.0 /nsqd \
        --broadcast-address=172.17.0.6 \
        --lookupd-tcp-address=172.17.0.3:4160


docker pull gliderlabs/registrator:latest

# 搭建服务注册
docker run -d \
   --name=registrator \
   --volume=/var/run/docker.sock:/tmp/docker.sock \
   gliderlabs/registrator:latest \
       --internal=false \
       --ip=172.17.0.6 \
     consul://172.17.0.3:8900
```

#### 运行

```shell
# /braid-game/login:v1.2.8 您的镜像

docker run -d  -p 14101:14222/tcp /braid-game/login:v1.2.8 \
    -consul http://172.17.0.3:8900 \
    -jaeger http://172.17.0.3:14268/api/traces \
    -nsqlookup 172.17.0.3:4161 \
    -nsqd 172.18.0.1:4150 \
    -redis redis://172.17.0.3:6379/0
```