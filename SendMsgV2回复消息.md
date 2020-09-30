### 发送回复消息


URL: http://127.0.0.1:8888/v1/LuaApiCaller

method :POST

##### WebAPi请求参数:
params:
```
{
  'qq':123456, #机器人QQ号
  'funcname':SendMsgV2, #调用方法类型
}
```

**回复群消息**
body(json):
```

{"ToUserUid":123456789,"SendToType":2,"SendMsgType":"ReplayMsg","Content":"回复内容","ReplayInfo":{"MsgSeq":301424,"MsgTime":1601480305,"UserID":1700487478,"RawContent":"没事发吧"}}

# ToUserUid 好友QQ/群ID/私聊对象QQ
# SendToType  1 为好友消息 2 发送群消息  3 发送私聊消息
# ReplayInfo  来自框架的消息参数结构 UserID 为原发送者 RawContent 为原内容

```

#### LuaApi发送文本

**⚠️我就不一一复制发送结构了 WebApi的Json 对应Lua里的table 映射规律是这样的 把Json的字段的引号都去掉 字段值的冒号换成=号 数组[]换成{}⚠️**

```
if data.Content == "SendMsgV2Test" then
        
        Api.Api_SendMsgV2( --群
            CurrentQQ,
            {
                ToUserUid = 987654321,
                SendToType = 2,
                SendMsgType = "ReplayMsg",
                ReplayInfo = {
                    MsgSeq = 301424,
                    MsgTime = 1601480305,
                    UserID = 987654321,
                    RawContent = "没事发吧"
                }
            }
        )
    end

```




------

