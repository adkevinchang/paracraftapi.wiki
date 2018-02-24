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

------------------------
NetworkMain:Connect(ip, port, username, password, tunnelClient)

------------------------
NetworkMain:Disconnect()

 
```