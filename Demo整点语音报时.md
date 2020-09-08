# 定时任务管理-Demo语音报时

**之前一直用linux下的Crontab 现在OPQ内置了定时任务属实是方便了很多..谁用谁知道 懂得人自然懂 会用的人自然会用 关于OPQ的XXXXX 不喜勿喷 嘿嘿 全部源码以及语音报时文件均在项目主页的`Plugins`目录下**

------

## 搭建指南

**Step 1 将项目主页`Plugins`目录的`TimeSilk`目录拉到本地的`Plugins`的目录中**

**Step 2 将项目主页`Plugins`目录的`CronDemo1.lua`文件拉到本地的`CronSchedules`的目录中**

**Step 3 通过WebApi或lua 添加定时任务**

```
POST
{"QQ":"123456789","Sepc":"0 0 */1 * * ?","FileName":"CronDemo1.lua","FuncName":"TimeReport"}
```
------

```
Lua
        Api.Api_AddCrons(
            {
                QQ = "123456789",
                Sepc = "0 0 */1 * * ?",
                FileName = "CronDemo1.lua",
                FuncName = "TimeReport"
            }
        )
```
## JustForFun