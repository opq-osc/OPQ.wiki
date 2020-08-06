## Lua 获取方式如下
```
function ReceiveFriendMsg(CurrentQQ, data)
    if data.MsgType == "FriendFileMsg" then
        --MsgType FriendFileMsg
        -- Content {"FileID":"36615b65f95b09df4de35ea1c783c368_fde7a4c0-4648-4ec3-b580-2a33006507ac","FileName":"QQ录屏20200601223847.mp4","FileSize":14689605,"Tips":"[好友文件]"}
        file = json.decode(data.Content)
        res =
            Api.Api_CallFunc(
            CurrentQQ,
            "OfflineFilleHandleSvr.pb_ftn_CMD_REQ_APPLY_DOWNLOAD-1200",
            {FileID = file.FileID}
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
'funcname': 'OfflineFilleHandleSvr.pb_ftn_CMD_REQ_APPLY_DOWNLOAD-1200'
}
```

body(json):

```
{
"FileID":"36615b65f95b09df4de35ea1c783c368_86e0deb3-9794-4f05-aef9-d0065552b2b0"
}
```
response(json)
```
{
"FileName": "xxxx.zip",
"FileSize": 7896301,
"FromUin": 1700487478,
"Url": "http://101.89.38.105:80/?ver=2&rkey=651e190973eff9bc8a1cbc3f4c0a51f7c60b75fcfeba810787ac788658794261718d8d4f5b3ab22dd68a026155bb8413ea6cee463dd115d523924d74b4465e4b"
}
```
**得到文件的Url 和文件名 正常下载保存即可**
