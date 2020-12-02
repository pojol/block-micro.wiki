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
b.RegistPlugin(
   braid.Tracing(
      jaegertracing.Name,
      jaegertracing.WithHTTP(jaegerAddr),
      jaegertracing.WithProbabilistic(0.1),
))
```

> 图示 `注`不用看里面的耗时～
[![image.png](https://i.postimg.cc/NGmSsKqs/image.png)](https://postimg.cc/5j9npN2T)


#### 采样率
> 通过 WithProbabilistic 可以设置tracer的采样率


#### 慢日志
* **WithSlowRequest** 设置整个链路的慢请求时间阀值(ms
* **WithSlowSpan** 设置单个调用的请求时间阀值(ms

> `注` 这里两项参数输出的慢日志，可以采用类似elk这类日志收集工具获取，通过日志中的requestid可以在jaeger ui 中定位到具体的链路。

> `注` 这两项日志将不受`采样率`影响，一旦确定必然会输出出来。