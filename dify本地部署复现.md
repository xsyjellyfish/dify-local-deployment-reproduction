# 一、环境前提（必须满足） #

WSL 启用 systemd
```bash
ps -p 1 -o comm=
#输出 systemd
```

# 二、环境清理
```bash
sudo apt purge -y \
  docker docker.io docker-ce docker-ce-cli \
  docker-compose docker-compose-plugin \
  containerd containerd.io runc

sudo rm -rf /var/lib/docker /var/lib/containerd /etc/docker
sudo apt autoremove -y

```
后重启wsl（在Windows里 wsl --shutdown）

# 三、安装docker
```bash
# 安装Docker
sudo apt update
sudo apt install -y docker.io

# 启动Docker服务
sudo systemctl start docker
sudo systemctl enable docker

# 安装Docker Compose
sudo apt install -y docker-compose

# 将当前用户添加到docker组（避免每次使用sudo）
sudo usermod -aG docker $USER

```
重启wsl

# 四、获取dify源码
```bash
# 克隆Dify仓库
git clone https://github.com/langgenius/dify.git
cd dify/docker
```

```bash
# 复制环境变量示例文件
cp .env.example .env
```

# 五、docker镜像源修改
```bash
sudo nano /etc/docker/daemon.json
```

```json
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.mirrors.ustc.edu.cn",
    "https://mirror.ccs.tencentyun.com"
  ]
}
```
重启生效：
```bash
sudo systemctl daemon-reload
sudo systemctl restart docker

```

验证：
```bash
docker info | grep -A 10 -i registry
```

不行的话执行以下命令清理残留
```bash
sudo pkill dockerd
sudo rm -f /var/run/docker.pid
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl restart docker

```

测试能否访问：
```bash
 docker pull redis:6-alpine
```


# docker compose可能版本不兼容
```bash
#执行这个
docker-compose version
#输出类似
docker-compose version 1.29.x
#那就有问题，就执行
docker compose version
#要是没输出就（有输出直接到下一步
sudo apt update
sudo apt install -y docker-compose-plugin
#还是在这个dify/docker目录下
docker compose up -d
docker compose ps
```









# 以下是我踩过的坑（不完全版

## wsl 模式
一般来说wsl默认是init模式，这个模式用不了，必须得换systemd。切模式之后原来装的docker必须全删重新装。
## 千万不要desktop和docker.io混用
我没研究出来Windows的docker desktop怎么成功，，，所以建议docker和dify全用Ubuntu，在Ubuntu里装docker.io，不要用docker-ce
## Docker 官方源 + 镜像源 + GPG key 混乱
不推荐用代理，一般来说Windows代理端口对wsl不可见，，，，
不推荐用别的镜像源，同一个命令一会成功一会失败,,，，
## 版本兼容
这个太恶心了，网上所有教程的compose版本都是29，但是这个版本我也不知道为什么用不了，要是出现以下内容大概就是版本问题：
ERROR: The Compose file './docker-compose.yaml' is invalid because:
services.plugin_daemon.depends_on contains unsupported option: 'required'
services.api.depends_on contains unsupported option: 'required'
services.worker.depends_on contains unsupported option: 'required'
services.worker_beat.depends_on contains unsupported option: 'required'
ERROR: The Compose file './docker-compose.yaml' is invalid because:
services.plugin_daemon.depends_on contains unsupported option: 'required'
services.api.depends_on contains unsupported option: 'required'
services.worker.depends_on contains unsupported option: 'required'
services.worker_beat.depends_on contains unsupported option: 'required'


*remark*
follow以上步骤也不一定能行，，我感觉我改了挺多莫名其妙的环境和配置的，但是我装了删删了装也不知道这些文件有没有reset，，，