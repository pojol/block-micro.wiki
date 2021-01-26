### Docker
> braid需要在docker中运行，用户可以按所需的系统来安装Docker。版本`v1.13.1+`


* Consul (必选
* Registerator (必选
* NSQ (可选
* Jaeger (可选
* Redis (可选
* Sankey (可选

***

> 为了方便，后续的外部依赖都是使用Docker的方式进行安装（如下⬇️

### Consul
> 在非`k8s`环境下，braid默认使用consul实现 `服务发现` `选举` 功能。

```shell
$ docker pull consul:1.6.2

# 这里为了方便测试所以只启动单个server，正式环境请按需求正确部署。
$ docker run \
   -d \
   -p 8500:8500 \
   --name=consul_s_1 \
   consul:1.6.2 agent -server -ui -node=s_1 -bootstrap-expect=1 -client=0.0.0.0
```


### Registerator
> 容器发现服务，Registerator用于将docker注册到consul。

```shell
$ docker pull gliderlabs/registrator:latest

# 注 172.17.0.1 是本机的docker0网关地址
$ docker run -d \
   --name=registrator \
   --volume=/var/run/docker.sock:/tmp/docker.sock \
   gliderlabs/registrator:latest \
       --internal=false \
       --ip=172.17.0.1 \
     consul://172.17.0.1:8500
```

### NSQ
> `可选` nsq服务于braid中 mailbox.clusterPub & mailbox.clusterSub ,它主要用于跨进程的消息发布和订阅。

```shell
$ docker pull nsqio/nsq:v1.2.0

# 注 --broadcast-address=172.17.0.1 提供外部访问的地址

# nsqlookup
$ docker run --name lookupd -p 4160:4160 -p 4161:4161 -d nsqio/nsq /nsqlookupd
# nsqd
$ docker run --name nsqd -p 4150:4150 -p 4151:4151 -d nsqio/nsq /nsqd --broadcast-address=172.17.0.1 --lookupd-tcp-address=172.17.0.1:4160
# admin
$ docker run -d --name nsqadmin -p 4171:4171 nsqio/nsq /nsqadmin --lookupd-http-address=172.17.0.1:4161
```

### Jaeger
> `可选`braid默认实现的Tracer依赖jaegertracing，如果需要在运行时打开tracer则需要进行安装。

```shell
$ docker pull jaegertracing/all-in-one:1.17.1

$ docker run --rm -d \
   -p 14250:14250/tcp \
   -p 14268:14268/tcp \
   -p 16686:16686/tcp \
   -p 5775:5775/udp \
   -p 5778:5778/tcp \
   -p 6831:6831/udp \
   -p 6832:6832/udp \
   jaegertracing/all-in-one:1.17.1
```

### Sankey
> `可选` sankey chart是braid提供的一种查看链路情况的web服务，它可以用来实时观察在集群中各个节点的链路情况，以及链路上的连接数量。（将来会扩展更多的信息，例如流量等...

> sankey 服务依赖于 link-cache 插件，只有当插件被注册到braid时，sankey才能提供正常服务。

```shell
$ docker pull braidgo/sankey:latest

$ docker run -d -p 8888:8888/tcp braidgo/sankey:latest \
    -consul http://172.17.0.1:8900 \
    -redis redis://172.17.0.1:6379/0
```

### Redis
> `可选` link-cache 插件#linkerredis# 依赖redis来实现链路缓存

```shell
$ docker pull redis:5.0.4

$ docker run -p 6379:6379 -v $PWD/data:/data -d redis:5.0.4 redis-server --appendonly yes
```