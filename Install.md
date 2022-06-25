## 使用 Docker 运行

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

运行 `docker compose up -d` 服务将会运行在 8080 端口, 也可以自行修改 `docker-compose.yml` 指定端口
运行后, 您可在 `data/dist` 目录中 修改静态文件, 在 `data/config.yml` 中修改配置信息