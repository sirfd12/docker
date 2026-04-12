# Docker 容器化部署与运维完全指南

> 本笔记基于实际运维问题整理，涵盖 Docker 原理、MySQL/Redis/Nginx 容器部署、数据持久化、常见错误排查等，所有步骤均为最优实践方案。

------

## 目录

1. Docker 核心原理
2. MySQL 容器部署与运维
3. Nginx 容器部署与排错
4. Redis 容器部署
5. 通用容器操作命令
6. 常见问题速查表

------

## 1. Docker 核心原理

### 1.1 镜像分层与写时复制

- **镜像**：多个只读层堆叠，每层对应 Dockerfile 指令。
- **容器**：镜像 + 可写层（Container Layer）。
- **写时复制**：修改文件时从只读层复制到可写层修改。
- **联合文件系统**：OverlayFS 等实现层合并。

### 1.2 数据持久化方式

| 方式     | 命令示例                         | 特点                        |
| :------- | :------------------------------- | :-------------------------- |
| 绑定挂载 | `-v /host/path:/container/path`  | 直接使用宿主机目录，最常用  |
| 卷       | `-v volume_name:/container/path` | Docker 管理，适合多容器共享 |
| 临时文件 | 无挂载                           | 容器删除后数据丢失          |

### 1.3 查看镜像层与容器大小

bash

```
# 查看镜像历史层
docker history nginx:latest

# 查看容器可写层大小（SIZE 列）
docker ps --size --filter name=容器名

# 查看宿主机挂载目录大小
du -sh /opt/mysql/data
```



------

## 2. MySQL 容器部署与运维

### 2.1 部署 MySQL 并挂载数据目录（最优方案）

**问题**：如何将 MySQL 数据持久化到宿主机，并设置自动重启？

**步骤**：

1. 创建宿主机目录结构
2. 启动容器，挂载配置、日志、数据目录
3. 设置重启策略
4. 验证持久化

**完整命令**：

bash

```
# 1. 创建目录
mkdir -p /opt/mysql/{conf,logs,data}

# 2. 启动容器
docker run -id \
  --name c_mysql \
  --restart unless-stopped \
  -p 3307:3306 \
  -v /opt/mysql/conf:/etc/mysql/conf.d \
  -v /opt/mysql/logs:/logs \
  -v /opt/mysql/data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=YourStrongP@ss \
  mysql:8.0
```



**参数解析**：

- `--restart unless-stopped`：宿主机重启后自动启动容器，除非手动停止。
- `-v` 挂载：将宿主机目录映射到容器内，数据持久化。
- `-e MYSQL_ROOT_PASSWORD`：初始化 root 密码（仅首次数据目录为空时生效）。

### 2.2 修改容器内 MySQL 默认端口（从 3306 改为其他）

**问题**：希望 MySQL 监听非 3306 端口。

**方案一：修改配置文件后重启容器**

bash

```
# 1. 进入容器
docker exec -it c_mysql bash

# 2. 修改配置文件（如 /etc/mysql/my.cnf）
vi /etc/mysql/my.cnf
# 在 [mysqld] 段添加：port = 3307

# 3. 重启容器
docker restart c_mysql

# 4. 验证
docker exec c_mysql netstat -tlnp | grep 3307
```



**方案二：重建容器时修改端口映射**

bash

```
# 注意：修改容器内端口需同时修改配置文件，且重建时映射新端口
docker stop c_mysql && docker rm c_mysql
docker run -id --name c_mysql -p 3307:3307 ... (其他参数不变)
```



### 2.3 容器可写层与宿主机挂载目录大小查看

**问题**：想知道数据是否真的存在宿主机，容器占用多少空间？

**命令**：

bash

```
# 查看容器可写层大小（应该很小）
docker ps --size --filter name=c_mysql

# 查看宿主机数据目录大小
du -sh /opt/mysql/data

# 查看各子目录占用
du -sh /opt/mysql/*
```



**原理**：由于数据目录已挂载，容器可写层仅存储运行时临时文件，通常 < 1MB。

### 2.4 重建容器后数据是否保留

**问题**：重新创建 MySQL 容器，之前的数据会丢失吗？

**答案**：**不会**，只要挂载相同的宿主机数据目录。容器启动脚本检测到 `/var/lib/mysql` 非空，会直接使用现有数据。

**验证步骤**：

bash

```
# 1. 删除旧容器（数据目录保留）
docker rm -f c_mysql

# 2. 用相同挂载重新创建
docker run -id --name c_mysql_new -v /opt/mysql/data:/var/lib/mysql ... mysql:8.0

# 3. 检查数据库
docker exec c_mysql_new mysql -p -e "SHOW DATABASES;"
```



**注意**：必须使用相同的 root 密码，否则会认证失败。

### 2.5 MySQL 登录报错 `ERROR 1045` 密码错误

**问题**：重建容器后，用原密码无法登录。

**原因**：数据目录中保存了旧密码，而新容器传入的 `MYSQL_ROOT_PASSWORD` 被忽略。

**解决方案（二选一）**：

**方案A：使用旧密码登录**（如果你记得第一次设置的密码）

**方案B：跳过权限表重置密码**

bash

```
# 1. 添加 skip-grant-tables 配置
echo "[mysqld]" > /opt/mysql/conf/skip.cnf
echo "skip-grant-tables" >> /opt/mysql/conf/skip.cnf

# 2. 重启容器
docker restart c_mysql

# 3. 无密码登录并修改密码
docker exec -it c_mysql mysql -u root
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';
EXIT;

# 4. 删除 skip.cnf 并重启
rm /opt/mysql/conf/skip.cnf
docker restart c_mysql
```



### 2.6 `mysql.sock` 文件红色闪烁

**问题**：在宿主机数据目录下看到 `mysql.sock` 为红色且闪烁。

**原因**：这是一个**损坏的符号链接**，指向不存在的目标文件。不影响 MySQL 运行。

**解决**：直接删除即可。

bash

```
rm -f /opt/mysql/data/mysql.sock
```



------

## 3. Nginx 容器部署与排错

### 3.1 部署 Nginx 并挂载配置/静态文件/日志（最优方案）

**问题**：需要自定义 Nginx 配置，并持久化日志。

**步骤**：

1. 创建宿主机目录
2. 提取默认配置（可选）
3. 启动容器

**完整命令**：

bash

```
# 1. 创建目录
mkdir -p /opt/nginx/{conf,conf.d,html,logs}

# 2. 提取默认站点配置（重要！）
docker run --rm nginx:latest cat /etc/nginx/conf.d/default.conf > /opt/nginx/conf.d/default.conf

# 3. 启动容器（不挂载主配置文件，仅挂载 conf.d 和静态文件）
docker run -d \
  --name my_nginx \
  --restart unless-stopped \
  -p 80:80 \
  -v /opt/nginx/conf.d:/etc/nginx/conf.d:ro \
  -v /opt/nginx/html:/usr/share/nginx/html:ro \
  -v /opt/nginx/logs:/var/log/nginx \
  nginx:latest
```



**为什么不需要挂载 `nginx.conf`？**
默认的 `nginx.conf` 已经包含 `include /etc/nginx/conf.d/*.conf;`，只需在 `conf.d` 目录放置自定义配置文件即可。

### 3.2 常见错误：`not a directory` 挂载文件失败

**错误信息**：

text

```
mount /opt/nginx/conf/nginx.conf:/etc/nginx/nginx.conf: not a directory
```



**原因**：宿主机 `/opt/nginx/conf/nginx.conf` 不存在或为目录，Docker 自动创建了目录，导致挂载类型不匹配。

**解决**：

bash

```
# 确保文件存在且为普通文件
mkdir -p /opt/nginx/conf
docker run --rm nginx:latest cat /etc/nginx/nginx.conf > /opt/nginx/conf/nginx.conf
```



**最佳实践**：尽量避免挂载单个文件，改用挂载整个配置目录。

### 3.3 错误：`Conflict. The container name is already in use`

**原因**：同名容器已存在（即使处于退出状态）。

**解决**：

bash

```
docker rm -f my_nginx   # 强制删除旧容器
```



### 3.4 错误：Nginx 容器无法访问静态文件（404 或连接重置）

**问题**：`curl http://localhost/index.html` 返回 `Connection reset by peer` 或 `404`。

**根本原因**：`/etc/nginx/conf.d/` 目录为空，导致 Nginx 没有加载任何 `server` 块，未监听端口。

**解决步骤**：

bash

```
# 1. 检查 conf.d 目录内容
ls /opt/nginx/conf.d/
# 如果为空，提取默认配置
docker run --rm nginx:latest cat /etc/nginx/conf.d/default.conf > /opt/nginx/conf.d/default.conf

# 2. 重启容器
docker restart my_nginx

# 3. 测试
curl http://localhost/index.html
```



### 3.5 错误：`iptables: No chain/target/match by that name`

**原因**：Docker 的 iptables 规则损坏（常见于 Docker 服务异常或手动修改规则后）。

**解决**：

bash

```
# 重启 Docker 服务（会短暂影响所有容器）
systemctl restart docker

# 然后重新启动 Nginx 容器
docker start my_nginx
```



如果仍失败，删除并重建容器：

bash

```
docker rm -f my_nginx
# 重新运行 3.1 中的部署命令
```



### 3.6 放置 HTML 文件测试

**问题**：如何将本地 HTML 文件放到 Nginx 容器中测试？

**步骤**：

bash

```
# 1. 将文件复制到宿主机挂载目录
cp /path/to/your/index.html /opt/nginx/html/

# 2. 确保权限可读
chmod 644 /opt/nginx/html/index.html

# 3. 访问测试
curl http://localhost/index.html
# 或浏览器 http://服务器IP/index.html
```



------

## 4. Redis 容器部署

### 4.1 部署 Redis 并持久化数据（最优方案）

**步骤**：

1. 拉取镜像
2. 创建宿主机数据目录
3. 启动容器，设置密码和持久化

**完整命令**：

bash

```
# 1. 创建目录
mkdir -p /opt/redis/data

# 2. 启动 Redis 容器
docker run -d \
  --name my_redis \
  --restart unless-stopped \
  -p 6379:6379 \
  -v /opt/redis/data:/data \
  redis:7.2-alpine \
  redis-server --requirepass YourStrongP@ss --appendonly yes
```



**参数说明**：

- `--appendonly yes`：开启 AOF 持久化
- `--requirepass`：设置访问密码
- `/data` 是 Redis 默认数据目录（RDB 和 AOF 文件存放位置）

### 4.2 验证 Redis

bash

```
docker exec -it my_redis redis-cli -a YourStrongP@ss ping
# 应返回 PONG
```



------

## 5. 通用容器操作命令

### 5.1 批量管理容器

bash

```
# 停止所有运行中的容器
docker stop $(docker ps -q)

# 删除所有容器（包括运行中，强制）
docker rm -f $(docker ps -aq)

# 删除所有已停止的容器
docker container prune

# 删除所有未使用的镜像
docker image prune -a
```



### 5.2 容器自启策略

bash

```
# 更新已存在容器的重启策略
docker update --restart unless-stopped 容器名

# 可选策略：no, always, on-failure, unless-stopped
```



### 5.3 进入容器调试

bash

```
# 交互式 shell
docker exec -it 容器名 bash   # 或 sh

# 查看容器内进程
docker exec 容器名 ps aux

# 查看容器内文件系统
docker exec 容器名 ls -l /path
```



### 5.4 查看容器日志

bash

```
# 实时日志
docker logs -f 容器名

# 最后100行
docker logs --tail 100 容器名
```



------

## 6. 常见问题速查表

| 问题现象                        | 可能原因           | 最优解决命令                                                 |
| :------------------------------ | :----------------- | :----------------------------------------------------------- |
| 容器无法启动，`not a directory` | 挂载文件类型不匹配 | 确保宿主机文件存在且为普通文件，或改用目录挂载               |
| 容器名称冲突                    | 同名容器已存在     | `docker rm -f 容器名`                                        |
| Nginx 访问 404                  | `conf.d` 目录为空  | 复制默认配置：`docker run --rm nginx:latest cat /etc/nginx/conf.d/default.conf > /opt/nginx/conf.d/default.conf` |
| Nginx 连接重置                  | Nginx 未监听端口   | 同上，添加配置文件后重启                                     |
| iptables 错误                   | Docker 规则损坏    | `systemctl restart docker`                                   |
| MySQL 密码错误                  | 重建容器密码不一致 | 使用 `skip-grant-tables` 重置密码                            |
| 容器不随 Docker 自启            | 未设置重启策略     | `docker update --restart unless-stopped 容器名`              |
| 宿主机挂载目录占双倍空间        | 误解               | 不会双倍，仅一份数据                                         |
| `mysql.sock` 红色闪烁           | 损坏的符号链接     | `rm -f /opt/mysql/data/mysql.sock`                           |

------

## 附录：最佳实践总结

1. **数据持久化**：始终使用 `-v` 挂载到宿主机固定目录，路径建议 `/opt/<服务名>`。
2. **重启策略**：生产环境容器一律添加 `--restart unless-stopped`。
3. **配置文件管理**：挂载整个配置目录，而非单个文件；提前复制默认配置。
4. **密码管理**：使用强密码，并记录首次设置的密码；或通过 `docker exec` 手动修改并备份。
5. **排错流程**：
   - `docker ps -a` 查看状态
   - `docker logs 容器名` 查看错误日志
   - `docker exec` 进入容器检查挂载和配置
   - 检查宿主机目录权限和内容
6. **容器重建**：删除容器前确保数据已持久化；重建时使用相同挂载路径。