### Sankey
> 流向图，用于监控链路上的连接数以及分布情况

* 使用
* 介绍

[![image.png](https://i.postimg.cc/13xV1fgk/image.png)](https://postimg.cc/RNRZcCLd)

#### 使用
```shell
$ docker pull braidgo/sankey:latest
$ docker run -d -p 8888:8888/tcp braidgo/sankey:latest \
    -consul http://172.17.0.1:8500 \
    -redis redis://172.17.0.1:6379/0
```

#### 介绍
* **服务节点** 每个竖型栏都代表了一个当前运行的服务节点，上面的名称是服务名+服务id+端口号
* **流向** 每个横条都代表了一个链路流向`A服务`访问`B服务`，横条的宽度描述当前链路中的连接数量。如上图表示的就是（gate->login 当前连接数51