## apps->Aries->Creator->Game->Network

### NetworkMain
>服务器操作入口类

```
(gl)script/apps/Aries/Creator/Game/Network/NetworkMain.lua;
local NetworkMain = commonlib.gettable("MyCompany.Aries.Game.Network.NetworkMain");
```

**公共方法**
```
WorldCommon.SaveWorld()
保存世界，无论世界是否有修改

------------------------
WorldCommon.SavePreviewImageIfNot()
保存预览图片

------------------------
WorldCommon.SaveWorldTag()
保存世界信息到tag.xml文件

 
```