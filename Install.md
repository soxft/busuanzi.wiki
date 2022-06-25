> 您可以选择以下三种方式运行

## 1. 源码编译运行

1. `git clone -b 126 --depth=1 https://github.com/soxft/busuanzi.git && cd busuanzi`
2. `go build -o busuanzi main.go`
3. 根据提示修改 config.yml
4. 编辑 dist/busuanzi.js 替换链接为自己的, 也可以编辑ts文件自行编译
5. 通过命令 `./busuanzi` 启动程序


## 2. 使用 Docker 运行

在一个空文件夹中创建名为 `docker-compose.yml` 的文件, 内容为
```docker-compose
version: "3"
services:
  redis:
    image: "redis:alpine"
    volumes:
      - ./data:/data
  
  bsz:
    image: "xcsoft/busuanzi:latest"
    ports:
      - "8080:8080"
    volumes:
      - ./data:/data
    links:
      - redis
    depends_on:
      - redis 
```

执行 `docker compose up -d` 服务将会运行在 8080 端口, 也可以自行修改 `docker-compose.yml` 指定端口
运行后, 您可在 `data/dist` 目录中 修改静态文件, 在 `data/config.yml` 中修改配置信息


## 3. 二进制文件运行

您可以在 release 页面的某些版本下找到 `**-linux-adm64.zip` 之类的压缩包, 通常下载它们, 在 linux 系统, x64架构下 可以直接运行.