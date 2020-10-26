### Sankey
> 流向图，用于监控链路上的连接数以及分布情况

[![image.png](https://i.postimg.cc/13xV1fgk/image.png)](https://postimg.cc/RNRZcCLd)

#### 使用
```shell
$ docker pull braidgo/sankey:latest
$ docker run -d -p 8888:8888/tcp braidgo/sankey:latest \
    -consul http://172.17.0.1:8500 \
    -redis redis://172.17.0.1:6379/0
```