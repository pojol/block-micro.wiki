## hello_service
> 初始化工程 `go version go1.13.3 darwin/amd64`

```shell
$ make hello_braid
$ cd hello_braid
$ vim main.go `:wq`
$ go mod init hello_braid
$ go get github.com/pojol/braid@v1.1.13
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

var (
	help bool

	consulAddr string
	jaegerAddr string

	// NodeName 节点名
	NodeName = "hello"
)

func initFlag() {
	flag.BoolVar(&help, "h", false, "this help")

	flag.StringVar(&consulAddr, "consul", "http://127.0.0.1:8900", "set consul address")
	flag.StringVar(&jaegerAddr, "jaeger", "http://127.0.0.1:9411/api/v2/spans", "set jaeger address")
}

type routeServer struct {
	bproto.ListenServer
}

type request struct {
	Msg string
}
type result struct {
	Msg string
}

// Routing 消息路由
func (rs *routeServer) Routing(ctx context.Context, req *bproto.RouteReq) (*bproto.RouteRes, error) {
	res := new(bproto.RouteRes)
	creq := &request{}
	cres := &result{}

	if req.Service == "sayhi" {

		err := json.Unmarshal(req.ReqBody, creq)
		if err != nil {
			return nil, err
		}

		log.Debugf("recv %s", creq.Msg)
		cres.Msg = "braid!"

		res.ResBody, err = json.Marshal(cres)
		if err != nil {
			return nil, err
		}
	}

	return res, nil
}

func main() {

	initFlag()

	flag.Parse()
	if help {
		flag.Usage()
		return
	}

	l := log.New(log.Config{
		Mode:   log.DebugMode,
		Path:   "/var/log/hello",
		Suffex: ".log",
	}, log.WithSys(log.Config{
		Mode:   log.DebugMode,
		Path:   "/var/log/hello",
		Suffex: ".sys",
	}))
	defer l.Close()

	elec, err := election.New(NodeName, consulAddr)
	if err != nil {
		log.Fatalf(err.Error())
	}
	elec.Run()

	tr := tracer.New(NodeName, jaegerAddr)
	tr.Init()

	s := server.New(NodeName, server.WithListen(":14222"), server.WithTracing())
	bproto.RegisterListenServer(server.Get(), &routeServer{})

	s.Run()

	ch := make(chan os.Signal)
	signal.Notify(ch, syscall.SIGTERM, syscall.SIGINT)
	<-ch

	elec.Close()
	s.Close()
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