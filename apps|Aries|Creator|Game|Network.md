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

### ServerManager
>服务器管理类

```
(gl)script/apps/Aries/Creator/Game/Network/ServerManager.lua
local ServerManager = commonlib.gettable("MyCompany.Aries.Game.Network.ServerManager");
```
**公共方法**
```
ServerManager.GetSingleton()
服务管理单例类

ServerManager:Init(host, port, username, tunnelClient)
初始化创建服务器（并创建服务器管理员）

参数
   host:string -- ip地址
   port:number -- 服务器端口
   username:string --用户名
   tunnelClient:class --类

ServerManager:Shutdown()
服务器关闭并清除用户

```
### WorldServer
>空间世界服务类

```
(gl)script/apps/Aries/Creator/Game/Network/WorldServer.lua;
local WorldServer = commonlib.gettable("MyCompany.Aries.Game.Network.WorldServer");
```
**公共方法**
```
WorldServer:Init(name, worldpath, server_manager, save_handler)
空间世界服务的初始化

参数
   name:string -- 世界名
   worldpath:string -- 空间地址
   server_manager:class --服务器管理
   save_handler:function --保存处理

------------------------

WorldServer:OnExit()
退出世界服务

------------------------

WorldServer:CreateAdminPlayer()
创建服务器主角

------------------------
```
### WorldClient
>空间世界的客户端
```
"(gl)script/apps/Aries/Creator/Game/Network/WorldClient.lua";
local WorldClient = commonlib.gettable("MyCompany.Aries.Game.Network.WorldClient");
```

**公共方法**

```
WorldClient:Init(name)
世界客户端的初始化

参数
   name:string -- 世界名

------------------------

WorldClient:Login(params)
客户端登录到指定服务器

参数
   params:table -- 登录的参数对象表 如：{ip, port, thread, username, password, name, tunnelClient}

```
### NetClientHandler
>连接客户端的逻辑处理类

```
(gl)script/apps/Aries/Creator/Game/Network/NetClientHandler.lua;
local NetClientHandler = commonlib.gettable("MyCompany.Aries.Game.Network.NetClientHandler");
```

