### 启动 docker 服务

`sudo systemctl start docker`

### 构建image
`docker build -t <dockernameortag>:<version> --compress .`

### 运行image
`docker run --name <alias> -p 6001:6001 -p 8880:8880 -dit <dockernameortag>:<version>`

### host 方式运行
docker run --name <alias> --net="host" -dit <dockernameortag>:<version>

### 导出image
`# for not running docker, use save:`
`docker save <dockernameortag> | gzip > mycontainer.tar.gz`

`# for running or paused docker, use export:`
`docker export <dockernameortag> | gzip > mycontainer.tar.gz`

`# load`
`gunzip -c mycontainer.tar.gz | docker load`
`# or`
`zcat mycontainer.tar.gz | docker load`

#############
# docker distribution - 官方 docker 镜像存储和管理 registry 服务
# harbor - 企业级 docker 镜像存储和管理 registry 服务