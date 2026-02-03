# 方法：Ollama Docker化 + 容器内直连容器名

## 失败尝试1：容器连宿主IP
容器访问宿主IP通不了（哈哈可能能通 但是我没研究出来怎么通
Ollama 只监听 127.0.0.1，不管怎么改docker-compose.yaml文件都没用，试着绕代理也没用，不建议用这个天坑方式。

## 成功方法：把ollama也放进docker
直接在 ~/dify/docker/docker-compose.yaml 这个目录下面
services下面加这一段
```bash
  ollama:
    image: ollama/ollama:latest
    container_name: docker-ollama-1
    restart: always
    volumes:
      - ollama:/root/.ollama
#不要加端口
```

然后在最下面的volumes区加一个
```bash
volumes:
  ollama:
```

加完重启
初次会拉取镜像时间比较久
```bash
docker compose down
docker compose up -d
```

进ollama容器
docker exec -it docker-ollama-1 bash

拉模型（这里用的是qwen）
ollama pull qwen2.5:7b

验证一下
ollama list
应该能看到qwen2.5:7b

验证服务
curl http://127.0.0.1:11434/api/tags
应该能看到模型列表


然后进dify配模型
字段	        值
URL	          http://ollama:11434
Model Name	    qwen2.5:7b
要填两个数字	4096 / 8192

成功！