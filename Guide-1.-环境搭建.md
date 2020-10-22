### Docker
> braid需要在docker中运行#容器发现# ，在测试环境中使用的docker版本号是`v1.13.1`

### Consul
> 在非`k8s`环境下，braid默认使用consul实现 `服务发现` `选举` 功能。

```shell
$ docker pull consul:1.6.2

# 这里为了方便测试所以只启动单个server，正式环境请按需求正确部署。
$ docker run \
   -d \
   -p 8900:8500 \
   --name=consul_s_1 \
   consul agent -server -ui -node=s_1 -bootstrap-expect=1 -client=0.0.0.0
```

### Jaeger
> （可选，braid默认实现的Tracer依赖jaegertracing，如果需要在运行时打开tracer则需要进行安装。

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

### Registerator

### Sankey

### Redis