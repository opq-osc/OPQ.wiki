## API的使用简介

api不能频繁访问(大于一秒一次),不然会返回错误...

大部分API请求方式都是POST

以下所有演示都以本机IP+默认端口演示

------

**关于请求信息中的sendToType:**

**为1时为好友会话,这时的toUser为对方的QQ号,groupid保持0就行**

**为2时是群聊,这时的toUser为群号,groupid填不填貌似都可以**

**为3时是临时会话,这时的toUser为对方的QQ号,groupid为发起临时会话的群号**

------

**关于WebAPI的返回:**

**一般返回Ret:0是成功(如果Bot没有反应可能是风控了,其他的返回都可能出问题了,但消息可能也可以发出去,如果请求太快会返回错误)**

<img src="https://cdn.jsdelivr.net/gh/yuban10703/BlogImgdata/img/20200626155934.png" alt="image-20200626155934929" style="zoom: 67%;" />

------

