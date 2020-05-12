1. 安装Docker

2. 安装依赖项
 * 安装consul
 ```shell
$ docker run \
    -d \
    -p 8900:8500 \
    --name=consul_s_1 \
    consul agent -server -ui -node=s_1 -bootstrap-expect=1 -client=0.0.0.0
 ```