### Docker 国内镜像加速器配置与常见误区总结（CentOS 7 环境）

#### 一、核心问题背景

在 CentOS 7 等 Linux 环境中安装 Docker 后，由于默认仓库 `registry-1.docker.io` 位于海外，国内网络环境下常出现以下现象：

- `docker pull` 速度极慢、卡顿或超时。
- `docker search` 直接报错 `connection refused` 或 `i/o timeout`。

#### 二、镜像加速器配置（解决 `docker pull` 问题）

**1. 原理说明**
修改 Docker 守护进程配置，添加国内镜像站地址。当执行 `docker pull` 时，Docker 会优先从配置的镜像站获取镜像层，大幅提升下载速度。

**2. 推荐镜像源列表（经测试长期有效）**

- DaoCloud：`https://docker.m.daocloud.io`
- DockerProxy：`https://dockerproxy.com`
- 网易：`https://hub-mirror.c.163.com`

**3. 操作步骤**

bash

```
# 创建或编辑 daemon.json 配置文件
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.com",
    "https://hub-mirror.c.163.com"
  ]
}
EOF

# 重启 Docker 服务
sudo systemctl daemon-reload
sudo systemctl restart docker

# 验证配置是否生效
docker info | grep -A 5 "Registry Mirrors"
```



**4. 验证拉取功能**

bash

```
docker pull nginx:alpine
```



若进度条显示从 `mirror` 地址下载，则配置成功。

------

#### 三、重要误区澄清：`docker search` 与加速器的关系

| 命令            | 数据流路径                                           | 是否受镜像加速器影响 |
| :-------------- | :--------------------------------------------------- | :------------------- |
| `docker pull`   | 通过 `registry-mirrors` 配置的镜像站拉取层数据       | **是**               |
| `docker search` | 直接请求 Docker Hub 官方搜索 API (`index.docker.io`) | **否**               |

**结论：**

- 无论 `daemon.json` 中配置了多少个镜像加速器，`docker search` **永远不会**走国内代理。
- 在国内网络环境中，`docker search` 报错 `connection refused` 属于正常现象，**不影响镜像拉取功能**。

------

#### 四、替代 `docker search` 的实用方案

| 场景需求       | 推荐方法                                                     |
| :------------- | :----------------------------------------------------------- |
| 日常查找镜像   | 直接通过浏览器访问 [Docker Hub 官网](https://hub.docker.com/) 搜索，记下准确镜像名后使用 `docker pull` 拉取。 |
| 命令行快速查询 | 使用 `curl` 调用国内镜像站提供的搜索 API（需注意接口稳定性）： `curl -s "https://hub-mirror.c.163.com/v1/search?q=关键词" | python -m json.tool` |
| 重度依赖命令行 | 安装阿里云 CLI 工具配合容器镜像服务插件，在阿里云仓库范围内搜索（需阿里云账号）。 |

------

#### 五、配置优化：清理失效镜像源

若配置文件中包含多个已失效或响应极慢的镜像源，Docker 在拉取时会依次尝试，增加等待时间。**仅保留 2~3 个高速稳定的源即可**。

**精简后推荐配置模板：**

json

```
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.com",
    "https://hub-mirror.c.163.com"
  ]
}
```



------

#### 六、故障排查速查表

| 错误现象                                               | 可能原因                   | 解决方法                                                     |
| :----------------------------------------------------- | :------------------------- | :----------------------------------------------------------- |
| `docker pull` 长时间无响应                             | DNS 污染或网络不通         | 临时修改 `/etc/resolv.conf` 为 `114.114.114.114`；检查防火墙。 |
| `x509: certificate signed by unknown authority`        | 系统时间与标准时间偏差过大 | `sudo ntpdate ntp.aliyun.com` 同步系统时间。                 |
| `Cannot connect to the Docker daemon`                  | Docker 服务未运行          | `sudo systemctl start docker`。                              |
| 配置加速器后 `docker info` 显示 `Registry Mirrors: []` | JSON 格式错误或路径不正确  | 检查 `/etc/docker/daemon.json` 是否存在多余逗号或括号，使用 `cat /etc/docker/daemon.json | python -m json.tool` 验证格式。 |

------

#### 七、总结金句

> **“镜像加速器管拉取不管搜索，`search` 报错不影响 `pull` 成功。”**
> 在国内生产环境使用 Docker，正确配置 `daemon.json` 加速器是必须步骤；而 `docker search` 命令则建议通过 Web 页面替代，不必纠结其命令行报错。