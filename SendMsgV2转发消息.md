### 发送转发消息

**通用转发 可以转发视频 图片 大表情 等复杂复合类型的消息 ForwordBuf ForwordField 参数字段来源收到的消息 一般用于 群<->群转发 好友 私聊未测试**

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

**转发群消息**
body(json):
```
# 转发视频
{"ToUserUid":123456789,"SendToType":2,"SendMsgType":"ForwordMsg","ForwordBuf":"CqYBMzA1MTAyMDEwMDA0MzYzMDM0MDIwMTAwMDIwNDBiN2RlYzk1MDIwMzdhMTNmNTAyMDQxYzRjOTc3YjAyMDQ1Zjc0MzI5ZTA0MTAyNGFmNDVkODBiNzBhM2UzMzMxMzk5MjhkNjI1N2QyZTAyMDM3YTFhZmQwMjAxMDAwNDE0MDAwMDAwMDg2NjY5NmM2NTc0Nzk3MDY1MDAwMDAwMDQzMTMwMzAzMxIQJK9F2Atwo+MzE5ko1iV9LhoIdGVzdC5tcDQgAigBML2uATjQBUCYDEoQV3V8fJJ8A6I6ujN9XPuVHVIGY2FtZXJhWKe7AWABeACQAQCYAQDCAQgoADgAWABgAQ==","ForwordField":19}
# ToUserUid 好友QQ/群ID/私聊对象QQ
# SendToType  1 为好友消息 2 发送群消息  3 发送私聊消息
# ForwordBuf 为base64编码后的消息体 一般由框架自动生成
# ForwordField 一般由框架自动生成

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
                SendMsgType = "ForwordMsg",
                ForwordBuf = "CqYBMzA1MTAyMDEwMDA0MzYzMDM0MDIwMTAwMDIwNDBiN2RlYzk1MDIwMzdhMTNmNTAyMDQxYzRjOTc3YjAyMDQ1Zjc0MzI5ZTA0MTAyNGFmNDVkODBiNzBhM2UzMzMxMzk5MjhkNjI1N2QyZTAyMDM3YTFhZmQwMjAxMDAwNDE0MDAwMDAwMDg2NjY5NmM2NTc0Nzk3MDY1MDAwMDAwMDQzMTMwMzAzMxIQJK9F2Atwo+MzE5ko1iV9LhoIdGVzdC5tcDQgAigBML2uATjQBUCYDEoQV3V8fJJ8A6I6ujN9XPuVHVIGY2FtZXJhWKe7AWABeACQAQCYAQDCAQgoADgAWABgAQ=="
                ForwordField = 19
            }
        )
    end

```




------

