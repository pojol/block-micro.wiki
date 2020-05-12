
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
> add compose file `braid_compose.yml`
```yaml
name : hello
mode : debug
tracing : true

install :
    - logger
    - election
    - tracer
    - register

config :
    logger_path : /var/log/hello
    logger_suffex : .sys

    register_listen_port : 14222
```
> add Dockerfile `Dockerfile`
```Dockerfile

FROM alpine

COPY ./hello_linux /tmp/app/
COPY ./braid_compose.yml /tmp/app/

WORKDIR /tmp/app

ENV SERVICE_TAGS=braid,hello
ENV SERVICE_14222_NAME=gateway


EXPOSE 14222

ENTRYPOINT ./hello_linux $0 $@

```
> main.go
```go

var (
	help bool

	consulAddr string
	jaegerAddr string
)

func initFlag() {
	flag.BoolVar(&help, "h", false, "this help")

	flag.StringVar(&consulAddr, "consul", "http://127.0.0.1:8900", "set consul address")
	flag.StringVar(&jaegerAddr, "jaeger", "http://127.0.0.1:9411/api/v2/spans", "set jaeger address")
}

func main() {

	initFlag()

	flag.Parse()
	if help {
		flag.Usage()
		return
	}

	composeFile, err := ioutil.ReadFile("braid_compose.yml")
	if err != nil {
		fmt.Println(err)
	}

	conf := &braid.ComposeConf{}
	err = yaml.Unmarshal([]byte(composeFile), conf)
	if err != nil {
		log.Fatalln(err)
	}

	err = braid.Compose(*conf, braid.DependConf{
		Consul: consulAddr,
		Jaeger: jaegerAddr,
	})
	if err != nil {
		log.Fatalln(err)
	}

	braid.Regist("sayhi", func(ctx context.Context, in []byte) (out []byte, err error) {
		req := request{}
		res := result{
			Msg: "braid!",
		}
		err = json.Unmarshal(in, &req)
		if err != nil {
			return nil, err
		}
		fmt.Println(req.Msg)

		out, err = json.Marshal(&res)
		if err != nil {
			return nil, err
		}

		return out, err
	})
        braid.Run()

	ch := make(chan os.Signal)
	signal.Notify(ch, syscall.SIGTERM, syscall.SIGINT)
	<-ch

	braid.Close()
}
```
```shell
# 编译进程
$ CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o braid_linux /Users/pojol/work/gohome/src/braid-hello/main.go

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