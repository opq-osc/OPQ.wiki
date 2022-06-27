## Token 申请
查看 [文档站](https://docs.opqbot.com/guide/manual.html#%E7%94%B3%E8%AF%B7-token)
下面的 **** 都是这个 token 呢
## 直接docker run运行
```shell
docker run -d --name opq -p 8888:8888 -e token=******* -e port=0.0.0.0:8888 opqbot/opq:latest
```
若你需要手动修改配置文件, 注意一下路径`/root/opqbot`请自行修改

> **Note**
> 在你想要手动修改配置文件前，你需要先创建好`/root/opqbot/CoreConf.conf`这个文件并且配置好再启动欧~ 否则CoreConf.conf将被删除！

```shell
docker run -d --name opq -p 8888:8888 -e token=******* -e port=0.0.0.0:8888 -v /root/opqbot/CoreConf.conf:/apps/CoreConf.conf opqbot/opq:latest
```
## 使用 docker-compose 运行 (推荐)
```yml
  opqbot:
    image: 'opqbot/opq:latest'
    ports:
      - '8888:8888'
    deploy:
      resources:
        limits:
          memory: 100M
    environment:
      - token=*******
      - port=0.0.0.0:8888
    container_name: opqbot
```
若你需要手动修改配置文件, 注意一下路径`/root/opqbot`请自行修改,和上面一样欧~
```yml
  opqbot:
    image: 'opqbot/opq:latest'
    ports:
      - '8888:8888'
    deploy:
      resources:
        limits:
          memory: 100M
    volumes:
      - './opqbot/CoreConf.conf:/apps/CoreConf.conf'
    environment:
      - token=*******
      - port=0.0.0.0:8888
    container_name: opqbot
```
