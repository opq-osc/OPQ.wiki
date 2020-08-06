## Lua 获取方式如下
```
function ReceiveGroupMsg(CurrentQQ, data)
       if data.MsgType == "GroupFileMsg" then
        --MsgType GroupFileMsg
        --Content {"FileID":"10b0402d-bfbf-4886-8dd1-38fce7f25766","FileName":"QQ录屏20200601223847.mp4","FileSize":14689605,"Tips":"[群文件]"}
        file = json.decode(data.Content)
        res =
            Api.Api_CallFunc(
            CurrentQQ,
            "OidbSvc.0x6d6_2",
            {
                GroupID = data.FromGroupId,
                FileID = file.FileID
            }
        )
        log.notice(" FileUrl Log\n%s", res.Url)
    end

    return 1
end
```
## WebApi 获取方式如下

URL:  http://127.0.0.1:8888/v1/LuaApiCaller

##### 请求信息:

params:

```
{
'qq': 123456789,  #bot的QQ
'funcname': 'OidbSvc.0x6d6_2'
}
```

body(json):

```
{
'GroupID':123456 #文件来源的群号
"FileID":"36615b65f95b09df4de35ea1c783c368_86e0deb3-9794-4f05-aef9-d0065552b2b0"
}
```
response(json)
```
{
"Ret": 0,
"Url": "http://tj-ctfs.ftn.qq.com/ftn_handler/c532fe6873b021ca317bbc0c513f8a0481ad69fadde14c94e37e2a57a6ffec8fdeec003af68c35b420ffebc00072a63fea66bd7a7adfd5f609ead4c12d7d2e91"
}
```
**得到文件的Url 和文件名 正常下载保存即可**
