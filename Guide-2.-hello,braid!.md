
## gateway
> 中间加一层网关，否则直接req/res没有参考意义
```shell
# 拉取网关服务 源码地址https://github.com/pojol/braid-gateway
$ docker pull braidgo/gateway

$ docker run -d  -p 21202:1202/tcp -p 6060:6060/tcp braidgo/gateway:latest \
    -consul http://172.17.0.1:8900 \
    -jaeger http://172.17.0.1:14268/api/traces
```


## hello_service
> 初始化工程
```shell
$ make braid_hello
$ cd braid_hello
$ vim main.go 
$ go get github.com/pojol/braid
```

> add Dockerfile `Dockerfile`
```Dockerfile

FROM alpine

COPY ./hello_linux /tmp/app/

WORKDIR /tmp/app

ENV SERVICE_TAGS=braid,hello
ENV SERVICE_14222_NAME=hello

EXPOSE 14222

ENTRYPOINT ./hello_linux $0 $@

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

	fmt.Println(req.Nod, req.Service)

	if req.Service == "sayhi" {

		err := json.Unmarshal(req.ReqBody, creq)
		if err != nil {
			return nil, err
		}

		log.Debugf("recv%v\n", creq.Msg)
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