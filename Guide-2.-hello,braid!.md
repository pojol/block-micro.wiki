

#### gateway


#### hello_service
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
    - register
    - tracer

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