> 您可以选择以下三种方式运行

## 1. 源码编译运行

1. `git clone https://github.com/soxft/busuanzi.git && cd busuanzi`
2. `go build -o busuanzi main.go`
3. 根据提示修改 config.yml
4. 编辑 dist/busuanzi.js 替换链接为自己的, 也可以编辑ts文件自行编译
5. 通过命令 `./busuanzi` 启动程序


## 2. 使用 Docker 运行 (Recommend)

在一个空文件夹中创建名为 `docker-compose.yaml` 的文件, 内容见 [docker-compose.yaml][1]

### 可选参数

 | 环境变量        | 参数说明                                                     |
 | ------------ | ------------------------------------------------------------ |
 | API_SERVER   | busuanzi.js API地址 需要转译                                   |
 | LOG_ENABLE   | 是否开启日志，默认 true                                         |
 | REDIS_ADDR   | Redis 地址, 默认为 redis:6379                                  |
 | REDIS_PWD    | Redis 密码，默认空                                             |

执行 `docker compose up -d` 服务将会运行在 8080 端口, 也可以自行修改 `docker-compose.yml` 指定端口

您也可以修改 `~/data/bsz/config.yaml` 自定义配置, 后重启容器

## 3. 二进制文件运行

您可以在 release 页面的某些版本下找到 `**-linux-adm64.zip` 之类的压缩包, 通常下载它们, 在 linux 系统, x64架构下 可以直接运行.

[1]: https://github.com/soxft/busuanzi/blob/main/docker-compose.yaml