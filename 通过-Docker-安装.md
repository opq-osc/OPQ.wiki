## 直接docker run运行
注意一下路径`/root/opqbot`请自行修改，需要你先创建好`/root/opqbot/CoreConf.conf`这个文件并且配置好再启动欧~
```shell
docker run -d --name opq -p 8888:8888 -v /root/opqbot/UsersConf:/apps/UsersConf \
                                      -v /root/opqbot/CoreConf.conf:/apps/CoreConf.conf \
                                      -v /root/opqbot/Plugins:/apps/Plugins \
                                      -v /root/opqbot/WebPlugins:/apps/WebPlugins \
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
      - './opqbot/UsersConf:/apps/UsersConf'
      - './opqbot/CoreConf.conf:/apps/CoreConf.conf'
      - './opqbot/Plugins:/apps/Plugins'
      - './opqbot/WebPlugins:/apps/WebPlugins'
    container_name: opqbot
```
