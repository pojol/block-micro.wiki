### 链式调用
> 这个指引主要完成两个目标 1. 链式调用， 2. 多节点

> 3个api `外部`login/guest & base/rename , `内部` mail/send

* 样例
* 服务节点
* 机器人

[![image.png](https://i.postimg.cc/HxNhsbPB/image.png)](https://postimg.cc/BLxgmP3K)

#### 样例
> 在[BraidSample](https://github.com/pojol/braid-sample)，有一份完整的样例。

## 服务节点

#### gate
> 用于模拟入口节点，可以负责一些`鉴权`,`限流`,`路由` 等功能

* Dockerfile (gate/bin/Dockerfile
``` shell
ENV SERVICE_TAGS=braid,gateway   # 在consul中打tag，用于braid发现服务。
ENV SERVICE_14001_NAME=gateway   # 明确定义服务名（否则registator会按自己规则生成
#ENV SERVICE_6060_IGNORE=true    # 如果当前docker需要打开多个端口（例如这里需要打开采样，可以使用这种方式避免将第二个端口注册到consul
ENV GOTRACEBACK=crash   # 开启crash，用于收集core（可选
```

#### base 
> 基础服务节点（假设用户量级少的话，这里可以聚合大部分业务逻辑。

#### login
> 登录服务节点（用户处理用户登录相关业务，当业务量大的时候，我们可以通过这种方式拆分业务。

#### mail
> 邮件服务节点

***

#### Bot
> 机器人服务,用于模拟用户行为,基于[httpbot](https://github.com/pojol/httpbot)

> 机器人目前拥有两种模式（并发执行，累增执行
* 并发执行

```shell
./bot -num 1000
```

* 累增执行
 * -num 100 每秒添加100个机器人
 * -lifetime 5 生命周期=5秒
 * -increase true 开启累增模式

```shell
./bot -num 100 -lifetime 5 -increase true
```

***

> 在这个sample中，除了构建和路由部分的逻辑，我们主要使用了3种传输方式。
* **POST** 外部到集群的普通http访问，这里也可以使用其他协议方式。
* **Invoke** 内部节点之间的传输（默认使用grpc
* **ClusterPub** 内部节点之间的消息发布&监听（默认使用nsq