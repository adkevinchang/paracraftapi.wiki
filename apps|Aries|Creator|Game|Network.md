## apps->Aries->Creator->Game->Network

### NetworkMain
>服务器操作入口类

```
(gl)script/apps/Aries/Creator/Game/Network/NetworkMain.lua;
local NetworkMain = commonlib.gettable("MyCompany.Aries.Game.Network.NetworkMain");
```

**公共方法**
```
NetworkMain:StartServer(host, port)
创建服务器
参数
   host:string -- ip地址
   port:number -- 服务器端口

------------------------
NetworkMain:Connect(ip, port, username, password, tunnelClient)
连接指定服务器

参数
   ip:string -- ip地址
   port:number -- 服务器端口
   username:string --用户名
   password:string --密码
   tunnelClient:class --类

------------------------
NetworkMain:Disconnect()
断开服务器连接
 
```

