### 发送语音消息 群/好友/私聊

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
##### 通过网络URL发送语音:

**发送好友语音消息**
body(json):
```
{"ToUserUid":123456789,"SendToType":1,"SendMsgType":"VoiceMsg","VoiceUrl":"http://grouptalk.c2c.qq.com/?ver=0&rkey=3062020101045b305902010102010102040b7dec9504243941693144434158744c6776496e467665316b6e53676d6231447959696a627a7952677702045f74294f041f0000000866696c6574797065000000013100000005636f64656300000001310400&filetype=1&voice_codec=1"}

```
**发送群语音消息**
body(json):
```

{"ToUserUid":123456789,"SendToType":2,"SendMsgType":"VoiceMsg","VoiceUrl":"http://grouptalk.c2c.qq.com/?ver=0&rkey=3062020101045b305902010102010102040b7dec9504243941693144434158744c6776496e467665316b6e53676d6231447959696a627a7952677702045f74294f041f0000000866696c6574797065000000013100000005636f64656300000001310400&filetype=1&voice_codec=1"}

```
**发送私聊语音**
body(json):
```

{"ToUserUid":987654321 ,"GroupID":123456789,"SendToType":3,"SendMsgType":"VoiceMsg","VoiceUrl":"http://grouptalk.c2c.qq.com/?ver=0&rkey=3062020101045b305902010102010102040b7dec9504243941693144434158744c6776496e467665316b6e53676d6231447959696a627a7952677702045f74294f041f0000000866696c6574797065000000013100000005636f64656300000001310400&filetype=1&voice_codec=1"}

# ToUserUid 好友QQ/群ID/私聊对象QQ
# GroupID 私聊对象所在的群ID
# SendToType  1 为好友消息 2 发送群消息  3 发送私聊消息
# VoiceUrl 有效的网络语音地址

```

##### 通过本地发送语音:


**发送好友语音消息**
body(json):
```
{"ToUserUid":123456789,"SendToType":1,"SendMsgType":"VoiceMsg","VoicePath":"./demo.silk"}

```
**发送群语音消息**
body(json):
```

{"ToUserUid":123456789,"SendToType":2,"SendMsgType":"VoiceMsg","VoicePath":"./demo.silk"}

```
**发送私聊语音**
body(json):
```
{"ToUserUid":987654321 ,"GroupID":123456789,"SendToType":3,"SendMsgType":"VoiceMsg","VoicePath":"./demo.silk"}

# PicPath 本地路语音路径
```


#### LuaApi 发送语音

**⚠️我就不一一复制发送结构了 WebApi的Json 对应Lua里的table 映射规律是这样的 把Json的字段的引号都去掉 字段值的冒号换成=号 数组[]换成{}⚠️**

```

--WebApi JsonBody {"ToUserUid":123456789,"SendToType":2,"SendMsgType":"VoiceMsg","VoicePath":"./demo.silk"}
if data.Content == "SendMsgV2Test" then
        Api.Api_SendMsgV2( --群
            CurrentQQ,
            {
                ToUserUid = 123456789,
                SendToType = 2,
                SendMsgType = "VoiceMsg",
                VoicePath = "./demo.silk"
            }
        )
    end

```

------

