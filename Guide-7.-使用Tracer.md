### Tracer
> 分布式链路追踪服务

> `注` 使用tracer需要依赖 jaeger

* 使用
* 采样率
* 慢日志

#### 使用tracer
> 需要将插件注册到braid
```go
b, _ := braid.New("")
b.RegistPlugin(braid.JaegerTracing(tracer.WithHTTP(jaegerAddr), tracer.WithProbabilistic(0.01)))
```

> 图示 `注`不用看里面的耗时～
[![image.png](https://i.postimg.cc/NGmSsKqs/image.png)](https://postimg.cc/5j9npN2T)


#### 采样率
> 通过 WithProbabilistic 可以设置tracer的采样率