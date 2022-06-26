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
      - ./data/redis:/data
  
  bsz:
    image: "xcsoft/busuanzi:104"
    ports:
      - "8080:8080"
    #volumes:
    #   - ./data/config.yaml:/app/config.yaml
    links:
      - redis
    depends_on:
      - redis 
    environment:
      DEBUG_ENABLE: true                          # DEBUG 模式
      LOG_ENABLE: true                            # 日志
      EXPIRE_TIME: 0
      API_SERVER: http:\/\/127.0.0.1:8080\/api    # 后端接口 注意转译
```

### 可选参数

 | 环境变量        | 参数说明                                                     |
 | ------------ | ------------------------------------------------------------ |
 | API_SERVER   | busuanzi.js API地址 需要转译: https:\/\/example.com\/api       |
 | DEBUG_ENABLE | 是否开启debug模式，默认 true                                    |
 | LOG_ENABLE   | 是否开启日志，默认 true                                         |
 | EXPIRE_TIME  | 统计数据过期时间 单位秒, 请输入整数 (无任何访问, 超过这个时间后, 统计数据将被清空, 0为不过期)，默认 `2592000` |

执行 `docker compose up -d` 服务将会运行在 8080 端口, 也可以自行修改 `docker-compose.yml` 指定端口
运行后, 您可在 `data/dist` 目录中 修改静态文件, 在 `data/config.yml` 中修改配置信息


## 3. 二进制文件运行

您可以在 release 页面的某些版本下找到 `**-linux-adm64.zip` 之类的压缩包, 通常下载它们, 在 linux 系统, x64架构下 可以直接运行.