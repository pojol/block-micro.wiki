## hello_service
> 初始化工程 `go version go1.13.3 darwin/amd64`

```shell
$ make hello_braid
$ cd hello_braid
$ vim main.go `:wq`
$ go mod init hello_braid
$ go get github.com/pojol/braid@v1.2.2
```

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

```shell
# 编译进程
$ CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o braid_linux /helloPath/main.go

# 编译 docker
$ docker build -t hello .

# 运行 docker
$ docker run -d -p 1401:14222/tcp hello:latest \
    -consul http://172.17.0.1:8900 \
    -jaeger http://172.17.0.1:14268/api/traces
```

## Client
```shell
# 模拟一次客户端请求
curl -H "Content-Type:application/json" -H "Data_Type:msg" -X POST --data '{"Msg":"hello"}' http://127.0.0.1:21202/v1/hello/sayhi

# {"Msg":"braid!"}
```

> tracing `http://localhost:16686/search`

[![image.png](https://i.postimg.cc/HncWcXnk/image.png)](https://postimg.cc/wRzYntDC)