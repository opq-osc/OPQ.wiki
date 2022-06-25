## 直接docker run运行
注意一下路径`/root/opqbot`请自行修改，需要你先创建好`/root/opqbot/CoreConf.conf`这个文件并且配置好再启动欧~
```shell
docker run -d --name opq -p 8888:8888 -v /root/opqbot/UsersConf:/data/opqbot/UsersConf \
                                      -v /root/opqbot/CoreConf.conf:/data/opqbot/CoreConf.conf \
                                      -v /root/opqbot/Plugins:/data/opqbot/Plugins \
                                      -v /root/opqbot/WebPlugins:/data/opqbot/WebPlugins \
                                      mcenjoy/opq:latest
```
## 使用 docker-compose 运行 (推荐)
```yml
  opqbot:
    image: 'mcenjoy/opq:latest'
    ports:
      - '8888:8888'
    deploy:
      resources:
        limits:
          memory: 100M
    volumes:
      - './opqbot/UsersConf:/data/opqbot/UsersConf'
      - './opqbot/CoreConf.conf:/data/opqbot/CoreConf.conf'
      - './opqbot/Plugins:/data/opqbot/Plugins'
      - './opqbot/WebPlugins:/data/opqbot/WebPlugins'
    container_name: opqbot
```
