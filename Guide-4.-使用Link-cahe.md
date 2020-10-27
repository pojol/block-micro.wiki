### 使用Link-cache
> link-cache 是braid中的链路缓存系统，默认提供linkerredis插件实现。用户可以在这个系统的支撑下进行一些业务逻辑上的优化，例如实现本地缓存。

> `注` 使用link-cache，需要依赖redis

* 使用
* 释放
* 宕机处理
* 负载均衡

***

#### 使用

> 开启link-cache，将linkerredis插件注册到braid。

```go
b.RegistPlugin(
	braid.LinkCache(linkerredis.Name, linkerredis.WithRedisAddr(redisAddr))
)
```

> 当开启link-cache后，所有带token（用户唯一凭证）的访问都会从linke-cache中获取

#### 释放

> link-cache 会自动进行链路查找，链接操作，以及当某些业务节点宕机后，进行自动释放。`注` 但是单个链接的`Unlink`操作是需要业务层维护的（这个离线通常指用户在设定的时间内没有访问，数据从热->冷）

```go
braid.Mailbox().ClusterPub(linkerredis.LinkerTopicUnlink, &mailbox.Message{ Body: []byte(token) })
```

#### 宕机处理
* 支持任意情况下的单点宕机行为
* 支持同名服务同时宕机（例如 basex3 节点全部宕机
* 当 parent 节点和 child 节点 同时全部宕机 (例如 gatex3->basex3，全部宕机。则链路中有一部分信息会无法被释放
  * 冗余的信息会导致服务中的链路长度信息有误（因为冗余链路的存在），这会导致负载均衡的权重值偏差。（可以通过重启节点进行手动释放）
  * 冗余不会导致业务层逻辑错误，当同一个token再次访问时，会被重定位到新的服务链路缓存中。

#### 对负载均衡的支持
> 当开启link-cache后，braid会默认同步服务中的链路信息到负载均衡器中。
* **开启前** 动态权重 = 物理权重(默认1024
* **开启后** 动态权重 = 物理权重 - 服务当前链接数 （连接数越多，权值越低