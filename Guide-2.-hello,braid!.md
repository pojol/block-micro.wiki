## hello_service
> 初始化工程 `go version go1.13.3 darwin/amd64`


* 搭建环境
* Dockerfile
* 示例代码
* 编译&运行
* 延展

#### 搭建环境

```shell
$ make hello_braid
$ cd hello_braid
$ vim main.go `:wq`
$ go mod init hello_braid
$ go get github.com/pojol/braid@v1.2.2
```

#### Dockerfile

> 添加 `Dockerfile`
```Dockerfile
# 获取 alpine 镜像作为基础镜像（注这个镜像不能使用cgo，需要在编译时指定`CGO_ENABLED=0`
FROM alpine

COPY ./hello_braid /tmp/app/

WORKDIR /tmp/app

# 添加标签用于服务发现
ENV SERVICE_TAGS=braid,hello
ENV SERVICE_14222_NAME=hello

EXPOSE 14222

ENTRYPOINT ./hello_braid $0 $@
```

#### 示例代码

> main.go
```go
func main() {

	b, _ := braid.New(
		"hello",
		mailboxnsq.WithLookupAddr([]string{"172.17.0.1:4161"}),
		mailboxnsq.WithNsqdAddr([]string{"172.17.0.1:4150"}))

	b.RegistPlugin(
		braid.Discover(
			discoverconsul.Name,
			discoverconsul.WithConsulAddr("http://172.17.0.1:8500")),
		braid.Balancer(balancerswrr.Name),
		braid.GRPCClient(grpcclient.Name),
		braid.Elector(
			electorconsul.Name,
			electorconsul.WithConsulAddr("http://172.17.0.1:8500"),
		),
		braid.LinkCache(linkerredis.Name, linkerredis.WithRedisAddr("redis://172.17.0.1:6379/0")),
		braid.JaegerTracing(tracer.WithHTTP("http://172.17.0.1:14268/api/traces"), tracer.WithProbabilistic(0.01)))

	b.Run()
	defer b.Close()

	e := echo.New()
	e.POST("/gate/hello", func(ctx echo.Context) error {
		ctx.Blob(http.StatusOK, "text/plain; charset=utf-8", []byte("braid"))
		return nil
	})

	err := e.Start(":14222")
	if err != nil {
		log.Fatalf("start echo err %s", err.Error())
	}

	ch := make(chan os.Signal)
	signal.Notify(ch, syscall.SIGTERM)
	<-ch

	if err := e.Shutdown(context.TODO()); err != nil {
		panic(err)
	}

}

```

#### 编译&运行

```shell
# 编译进程
$ CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o hello_braid main.go

# 编译 docker
$ docker build -t hello .

# 运行 docker
$ docker run -d -p 1401:14222/tcp hello:latest
```

> 没有错的话，这个时候在consul中已经能看到刚刚运行的服务了
> http://localhost:8500/ui

[![image.png](https://i.postimg.cc/jjjkf4xc/image.png)](https://postimg.cc/ZW1ct3yv)

## Client
```shell
# 模拟一次客户端请求
$ curl -H "Content-Type:application/json" -H "Data_Type:msg" -X POST --data '{"Msg":"hello"}' http://127.0.0.1:14001/gate/hello
# {"Msg":"braid"}
```

---
#### 延展内容

> 🌟 虽然这里 pingpong 测试成功了，但其实走的还是 echo http 的业务逻辑，并没有真正使用到barid。

> 您可以接着往下看`多链路`的Guide来看到更多的 braid 使用方式，也可以在这个 hello_braid 的sample里 实验下braid 在单服务中也可以使用到的功能。

* Elector
> 使用elector服务，通过mailbox来订阅elector消息（进程内异步，底层采用的是channel所以这里不需要考虑锁）

```go
// 添加在 braid.run() 之前

// 添加一个共享型的 consumer ，此类订阅者都能接受到一份`拷贝`消息。
consumer, _ := braid.Mailbox().ProcSub(elector.StateChange).AddShared()
consumer.OnArrived(func(msg *mailbox.Message) error {

	sc := elector.DecodeStateChangeMsg(msg)
	fmt.Println("current service state =>", sc.State)

	return nil
})
```

```shell
current service state => elector_slave    # 循环竞争master
current service state => elector_slave
current service state => elector_master   # 成功成为master
```