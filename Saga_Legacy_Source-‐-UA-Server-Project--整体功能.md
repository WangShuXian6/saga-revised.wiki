### root

| 文件路径                                   | 功能                                                         |
| ------------------------------------------ | ------------------------------------------------------------ |
| Saga.sln                                                 | 整个Saga游戏的解决方案，包含了多个项目                        |
| Saga_vs2008.sln                                          | 整个Saga游戏的解决方案，包含了多个项目                        |
| SagaMONO.bat                                             | 用于编译和构建SagaLegacy项目的批处理脚本                      |
| additionDB.xml | additionDB.xml文件用于存储数据              |
| DB Editor/LoginConfig.cs                    | 定义和管理登录配置信息的类                                     |
| DB Editor/WorldConfig.cs                    | 定义和管理世界服务器的配置信息的类                             |
| DB Editor/MapConfig.cs                      | 定义和管理地图服务器的配置信息的类                             |
| DB Editor/fr_Main.cs                        | 显示数据库编辑器的主窗体类                                   |
| DB Editor/fr_Main.Designer.cs               | 数据库编辑器主窗体类的设计代码                               |
| DB Editor/Program.cs                        | 数据库编辑器的入口点，用于启动登录服务器                      |
| DB Editor/Objects/CharServer.cs             | 表示一个角色服务器的类                                       |
| DB Editor/Objects/MapServer.cs               | 表示一个地图服务器的类                                       |
| DB Editor/Properties/AssemblyInfo.cs         | 包含程序集的元数据和属性设置                                 |
| DB Editor/Properties/Resources.Designer.cs   | 自动生成的资源文件，用于查找本地化字符串和位图等资源         |
| DB Editor/Properties/Settings.Designer.cs    | 自动生成的文件，定义应用程序的设置属性                         |
| SagaLogin/LoginServer.cs                     | 提供登录服务器的启动和管理功能                               |
| SagaLogin/LoginConfig.cs                     | 定义和管理登录配置信息的类                                   |
| SagaLogin/LoginClientManager.cs              | 管理登录客户端连接的类                                       |
| SagaLogin/MapHeartbeat.cs                    | 地图心跳类，用于发送和接收地图服务器的心跳                    |
| SagaLogin/LoginClient.cs                     | 表示一个登录客户端的类                                       |
| SagaLogin/Config/Config.cs                           | 管理角色的配置信息                                 |
| SagaLogin/Packets/Client/SendMapPing.cs              | 处理发送地图ping的客户端数据包                        |
| SagaLogin/Packets/Client/CreateChar.cs               | 处理创建角色的客户端数据包                             |
| SagaLogin/Packets/Client/SelectChar.cs               | 处理选择角色的客户端数据包                             |
| SagaLogin/Packets/Client/SendGUID.cs                 | 处理发送GUID的客户端数据包                            |
| SagaLogin/Packets/Client/SelectServer.cs             | 处理选择服务器的客户端数据包                            |
| SagaLogin/Packets/Client/WantCharList.cs             | 处理请求角色列表的客户端数据包                           |
| SagaLogin/Packets/Client/WantServerList.cs           | 处理请求服务器列表的客户端数据包                          |
| SagaLogin/Packets/Client/DeleteChar.cs               | 处理删除角色的客户端数据包                             |
| SagaLogin/Packets/Client/SendKey.cs                  | 处理发送密钥的客户端数据包                             |
| SagaLogin/Packets/Client/SendLoginPing.cs            | 处理发送登录ping的客户端数据包                          |
| SagaLogin/Packets/Client/SendLogin.cs                | 处理发送登录信息的客户端数据包                           |
| SagaLogin/Packets/Client/GwLogout.cs                 | 处理游戏网关注销的客户端数据包                           |
| SagaLogin/Packets/Client/SendVersion.cs              | 处理发送版本信息的客户端数据包                           |
| SagaLogin/Packets/Client/SendCRC.cs                  | 处理发送CRC校验信息的客户端数据包                        |
| SagaLogin/Packets/Client/GetCharData.cs              | 处理获取角色数据的客户端数据包                           |
| SagaLogin/Packets/Client/GwRequestNew.cs         | 构建一个登录系统的功能，用于处理客户端请求发送到服务器的数据包 |
| SagaLogin/Packets/Map/Get/Identify.cs             | 处理来自地图服务器的识别请求并解析相关数据                     |
| SagaLogin/Packets/Map/Get/MapPong.cs              | 构建并发送地图服务器的响应消息到客户端                         |
| SagaLogin/Packets/Map/Send/MapPing.cs              | 构建并发送地图服务器的Ping消息到客户端                        |
| SagaLogin/Packets/Map/Send/IdentAnswer.cs          | 处理来自地图服务器的识别回应消息并解析相关数据                 |
| SagaLogin/Packets/Server/ClientKick.cs           | 客户端被服务器踢出的相关处理和处理与之相关的数据包             |
| SagaLogin/Packets/Server/SendServerList.cs       | 构建并发送服务器列表数据包到客户端                           |
| SagaLogin/Packets/Server/Identify.cs             | 处理来自服务器的识别请求消息并解析相关数据                     |
| SagaLogin/Packets/Server/ResponseRequest.cs      | 构建并发送响应请求数据包到客户端                             |
| SagaLogin/Packets/Server/LoginPong.cs            | 构建并发送登录服务器的响应消息到客户端                         |
| SagaLogin/Packets/Server/SendCharList.cs         | 构建并发送角色列表数据包到客户端                             |
| SagaLogin/Packets/Server/SendError.cs            | 构建并发送错误消息数据包到客户端                             |
| SagaLogin/Packets/Server/AskCRC.cs               | 构建并发送CRC验证请求数据包到客户端                          |
| SagaLogin/Packets/Server/MapPong.cs              | 构建并发送地图服务器的响应消息到客户端                         |
| SagaLogin/Packets/Server/SendToMapServer.cs      | 构建并发送数据包到地图服务器                                  |
| SagaLogin/Packets/Server/SendAck.cs              | 构建并发送确认消息数据包到客户端                             |
| SagaLogin/Packets/Server/SendCharData.cs | 构建发送角色数据的数据包 |
| SagaLogin/Packets/Server/LoginAnswer.cs | 构建发送登录回复数据包 |
| SagaLogin/Objects/CharServer.cs | 管理角色服务器的信息 |
| SagaLogin/Objects/MapServer.cs | 管理地图服务器的信息 |
| SagaLogin/Properties/AssemblyInfo.cs | 设置程序集属性 |
| DB4OServer/DBServerConfig.cs | 管理数据库服务器的配置信息 |
| DB4OServer/Program.cs | 启动和管理基于Db4o数据库的服务器 |
| DB4OServer/Properties/AssemblyInfo.cs | 设置程序集属性 |
| SagaGateWay/MapSession.cs | 处理与地图服务器的会话 |
| SagaGateWay/GatewayClient.cs | 处理与网关客户端的连接和通信 |
| SagaGateWay/ControlPanelLoginSession.cs | 处理控制面板登录会话 |
| SagaGateWay/ControlPanelClientManager.cs | 管理控制面板客户端的连接和断开 |
| SagaGateWay/LoginSession.cs | 处理登录会话 |
| SagaGateWay/GatewayClientManager.cs | 管理网关客户端的连接和会话ID分配 |
| SagaGateWay/GatewayConfig.cs | 处理网关的配置信息 |
| SagaGateWay/ControlPanelClient.cs | 处理与控制面板客户端的连接和通信 |
| --- | --- |
| SagaGateWay/Gateway.cs | 构建包含登录系统、服务器和客户端之间的通信处理 |
| SagaGateWay/Packets/Client/SendIdentify.cs | 客户端向服务器发送身份验证信息 |
| SagaGateWay/Packets/Client/SendGUID.cs | 客户端向服务器发送GUID信息 |
| SagaGateWay/Packets/Client/SendKey.cs | 客户端向服务器发送密钥信息 |
| SagaGateWay/Packets/Client/RequestSession.cs | 客户端向服务器请求会话信息 |
| SagaGateWay/Packets/Client/SendUniversal.cs | 客户端向服务器发送通用数据包 |
| SagaGateWay/Packets/Client/MapPong.cs | 服务器向客户端发送地图Pong数据包 |
| SagaGateWay/Packets/Client/CPCommand.cs | 客户端向服务器发送控制面板命令 |
| SagaGateWay/Packets/Map/Get/SendIdentify.cs | 客户端向服务器发送身份验证信息 |
| SagaGateWay/Packets/Map/Get/ClientKick.cs | 客户端向服务器发送踢出客户端的信息 |
| SagaGateWay/Packets/Map/Get/SendGUID.cs | 客户端向服务器发送GUID信息 |
| SagaGateWay/Packets/Map/Get/SendKey.cs | 客户端向服务器发送密钥信息 |
| SagaGateWay/Packets/Map/Get/SendUniversal.cs | 客户端向服务器发送通用数据包 |
| SagaGateWay/Packets/Map/Send/SendIdentify.cs | 服务器向客户端发送身份验证信息 此处待定 |
| SagaGateWay/Packets/Server/SendIdentify.cs | 服务器向客户端发送身份验证信息 此处待定|
| SagaGateWay/Packets/Server/CPReturn.cs | 服务器向客户端发送控制面板返回信息 |
| SagaGateWay/Packets/Server/SendKey.cs | 发送密钥给客户端 |
| SagaGateWay/Packets/Server/AskGUID.cs | 处理客户端请求GUID |
| SagaGateWay/Packets/Server/SendPacket.cs | 向客户端发送数据的数据包 |
| SagaGateWay/Packets/Login/Get/SendIdentify.cs | 发送身份验证请求给客户端 |
| SagaGateWay/Packets/Login/Get/ClientKick.cs | 处理踢出客户端请求 |
| SagaGateWay/Packets/Login/Get/SendGUID.cs | 发送GUID给客户端 |
| SagaGateWay/Packets/Login/Get/SendToMap.cs | 处理发送GUID至地图的请求 |
| SagaGateWay/Packets/Login/Get/ResponseRequest.cs | 处理请求响应的数据包 |
| SagaGateWay/Packets/Login/Get/SendKey.cs | 发送密钥给客户端 |
| SagaGateWay/Packets/Login/Get/SendLoginPong.cs | 发送登录验证响应给客户端 |
| SagaGateWay/Packets/Login/Get/SendUniversal.cs | 发送通用数据给客户端 |
| SagaGateWay/Packets/Login/Send/Logout.cs | 发送登出指令给客户端 |
| SagaGateWay/Packets/Login/Send/NewClient.cs | 请求新客户端的GUID |
| SagaGateWay/Packets/Login/Send/MapPing.cs | 发送地图ping请求给客户端 |
| SagaGateWay/Packets/Login/Send/LoginPing.cs | 发送登录ping请求给客户端 |
| SagaGateWay/Properties/AssemblyInfo.cs | 设置程序集的相关属性信息 |
| SagaDB/ActorDB.cs | 包含与角色和数据库交互相关的方法，用于保存和更新角色、道具、技能、任务等信息。 |
| SagaDB/db4oUserDB.cs | 实现了UserDB接口，用于连接和操作数据库，并进行用户数据的写入、获取等操作。 |
| SagaDB/MySQLActorDB.cs | 与MySQL数据库连接并进行角色相关的操作，如创建、保存和删除角色，处理物品、技能和任务等。 |
| SagaDB/UserDB.cs | 定义了UserDB接口，包含与用户数据库交互的方法，如写入用户、获取用户、检查密码等。 |
| SagaDB/MSSQLUserDB.cs | 连接和操作SQL Server数据库，实现UserDB接口的类，包含用户数据的写入、获取和密码验证等功能。 |
| SagaDB/MSSQLOperator.cs | 用于连接和操作SQL Server数据库的类，提供打开和关闭连接、执行SQL语句等方法。 |
| SagaDB/DatabaseWaitress.cs | 实现了基于等待事件的协调机制，用于协调线程之间的等待和通知操作。 |
| SagaDB/DatUserDB.cs | 实现了UserDB接口，用于连接和操作数据库，并进行用户数据的写入、获取等操作，包含提供文件操作的私有方法。 |
| SagaDB/db40ActorDB.cs | 与数据库（使用Db4o）进行角色相关的操作，包括创建、保存和删除角色，处理物品、技能和任务等。 |
| SagaDB/MSSQLActorDB.cs | 连接和操作SQL Server数据库，用于处理角色相关的操作，并实现了ActorDB接口。 |
| SagaDB/DatActorDB.cs | 用于处理角色实例的类，实现了ActorDB接口，包含创建、保存和删除角色等方法，以及与文件相关的方法。 |
| SagaDB/MySQLUserDB.cs | 与MySQL数据库连接和交互，实现了UserDB接口，包含用户数据的写入、获取和密码验证等功能。 |
| SagaDB/User.cs | 定义了用户对象的类，包含用户属性和角色相关的字段和方法。 |
| SagaDB/Items/Weapon.cs | 定义了武器属性、信息和工厂类，用于创建和获取武器对象及其信息。 |
| SagaDB/Items/Enum_Addition.cs | 定义了加成类型的枚举，用于表示不同类型的加成。 |
| SagaDB/Items/Item.cs | 定义了表示游戏物品的类，包含物品的属性和解析方法。 |
| SagaDB/Items/Slots.cs | 定义了一个未定义任何成员的公共类。 |
| SagaDB/Items/AdditionFactory.cs | 包含了若干静态方法和字段，用于管理加成物品。 |
| SagaDB/Items/Inventory.cs | 实现了角色的物品管理功能。 |
| SagaDB/Items/MarketplaceItem.cs | 定义了一个MarketplaceItem类，用于管理游戏中的市场物品。 |
| SagaDB/Items/Bonus.cs | 定义了一个Bonus类，用于表示加成效果和值。 |
| SagaDB/Actors/Addition.cs | 定义了一个抽象类Addition，用于表示玩家加成奖励。 |
| SagaDB/Actors/ActorNPC.cs | 定义了ActorNPC类，表示游戏中的NPC角色。 |
| SagaDB/Actors/ActorPC.cs | 定义了ActorPC类，表示游戏中的玩家角色。 |
| SagaDB/Actors/ActorItem.cs | 定义了ActorItem类，继承自Actor类，表示游戏中的物品角色。 |
| SagaDB/Actors/Actor.cs | 定义了一个Actor类，表示游戏中的角色。 |
| SagaDB/Actors/ActorEventHandler.cs | 定义了一个ActorEventHandler接口，包含了各种角色相关的事件处理方法。 |
| SagaDB/Actors/BattleStatus.cs | 定义了BattleStatus类，表示游戏中的战斗状态。 |
| SagaDB/Properties/AssemblyInfo.cs | 文件中定义了程序集的属性信息。 |
| SagaDB/Mail/Mail.cs | 定义了一个Mail类，表示邮件。 |
| SagaDB/Quest/Step.cs | 定义了一个Step类，用于处理任务步骤。 |
| SagaDB/Quest/Quest.cs | 定义了一个Quest类，表示游戏中的任务。 |
| SagaLib/Singleton.cs                                      | 实现了泛型的单例模式                 |
| SagaLib/ClientManager.cs                                   | 管理客户端连接和数据包处理的类         |
| SagaLib/Client.cs                                           | 定义了客户端对象和相关操作方法         |
| SagaLib/WorldConfig.cs                                     | 存储世界配置信息的类                   |
| SagaLib/NetIO.cs                                            | 处理网络输入输出的类                   |
| SagaLib/Encryption.cs                                      | 提供加密和解密功能的类                 |
| SagaLib/XmlParser.cs                                       | 解析和处理XML文件的类                   |
| SagaLib/Logger.cs                                          | 记录日志信息的类                       |
| SagaLib/Structures.cs                                      | 定义数据包结构的类                     |
| SagaLib/Global.cs                                          | 提供全局的方法和常量                   |
| SagaLib/Tasks/MultiRunTask.cs                              | 创建和执行定时任务的类                 |
| SagaLib/Tasks/SingleRunTask.cs                             | 创建和执行一次性任务的类               |
| SagaLib/Packets/Server/SendKey.cs                          | 向客户端发送密钥的类                   |
| SagaLib/Packets/Server/AskGUID.cs                          | 向客户端发送请求获取全局唯一标识符的类   |
| SagaLib/Properties/AssemblyInfo.cs                         | 定义程序集的元数据信息的类              |
| DB Editor/DB Editor_vs2008.csproj                          | 用于构建DB Editor应用程序的工程文件    |
| DB Editor/DB Editor.csproj                                       | 构建一个用于编辑数据库的Windows应用程序                  |
| SagaLogin/SagaLogin.csproj                                      | 构建一个用于登录相关功能的应用程序                     |
| SagaLogin/SagaLogin_vs2008.csproj                               | 构建一个用于登录相关功能的应用程序（使用Visual Studio 2008） |
| Diagrams/Diagrams_vs2008.csproj                                 | 构建一个库用于创建和处理图表                           |
| Diagrams/Diagrams.csproj                                        | 构建一个库用于创建和处理图表                           |
| DB4OServer/DB4OServer_vs2008.csproj                             | 构建一个用于处理数据库的服务器程序                      |
| DB4OServer/DB4OServer.csproj                                    | 构建一个用于处理数据库的服务器程序                      |
| SagaGateWay/SagaGateWay_vs2008.csproj                           | 构建一个用于网络通信的网关应用程序                      |
| SagaGateWay/SagaGateWay.csproj                                  | 构建一个用于网络通信的网关应用程序                      |
| SagaDB/SagaDB_vs2008.csproj                                     | 构建一个数据库操作库                          |
| SagaDB/SagaDB.csproj                                            | 构建一个数据库操作库                          |
| SagaLib/SagaLib.csproj                                          | 构建一个通用的类库                             |
| SagaLib/SagaLib_vs2008.csproj                                   | 构建一个通用的类库（使用Visual Studio 2008）          |





### SagaScripts

| 文件路径 | 功能描述 |
| --- | --- |
| SagaScripts/npcs/KafraMailBox.cs | 实现了可点击的Kafra邮箱，用于处理任务和物品交易。 |
| SagaScripts/npcs/Hod_f01/Tevez.cs | 定义了NPC Tevez，用于与玩家进行对话和交互。 |
| SagaScripts/npcs/Hod_f01/Menno.cs | 定义了NPC Menno，处理物品制作和交换规则。 |
| SagaScripts/npcs/Hod_f01/Arolas.cs | 定义了NPC Arolas Botolph，处理任务和对话交互。 |
| SagaScripts/npcs/Hod_f01/Denev.cs | 定义了NPC Denev，实现了一系列对话和导航点设置。 |
| SagaScripts/npcs/Hod_f01/Ivo.cs | 定义了NPC Ivo Stover，实现了与玩家的对话交互和特定对话文本的显示。 |
| SagaScripts/npcs/Hod_f01/Nolang.cs | 定义了NPC Nolang，实现了一系列初始化方法和按钮点击事件的处理。 |
| SagaScripts/npcs/Hod_f01/Az.cs | 定义了NPC Az Askew，实现了与玩家的对话交互和任务步骤的处理。 |
| SagaScripts/npcs/Hod_f01/Zarko.cs | 定义了NPC Zarko，包含了与玩家交互和任务奖励等逻辑的脚本。 |
| SagaScripts/npcs/Hod_f01/Shelphy.cs | 实现了NPC Shelphy，用于处理对话和一些属性的设置。 |
| SagaScripts/npcs/Hod_f01/Clerd.cs | 定义了NPC Clerd，包含了对话和任务处理的方法。 |
| SagaScripts/npcs/Hod_f01/Vester.cs | 定义了NPC Vester，用于与玩家进行对话交互，并设置了相关属性。 |
| SagaScripts/npcs/Hod_f01/Alfons.cs | 定义了NPC Alfons，实现了与玩家的对话交互和任务处理。 |
| SagaScripts/npcs/Hod_f01/Scacciano.cs | 控制Scacciano Morrigan NPC的行为，并处理任务和奖励逻辑。 |
| SagaScripts/npcs/Hod_f01/Eind.cs | 实现了NPC Eind，用于与玩家进行对话交互，并设置了相关属性。 |
| SagaScripts/npcs/Hod_f01/Knightdagger.cs | 定义了NPC Knightdagger，包含了一些初始化和按钮点击的逻辑。 |
| SagaScripts/npcs/Hod_f01/QuestHandlers/6.cs                         | 处理任务编号为6的任务步骤                        |
| SagaScripts/npcs/Hod_f01/QuestHandlers/333.cs                       | 处理任务编号为333的任务步骤                      |
| SagaScripts/npcs/Hod_f01/QuestHandlers/334.cs                       | 处理任务编号为334的任务步骤                      |
| SagaScripts/npcs/Hod_f01/QuestHandlers/25.cs                        | 处理任务编号为25的任务步骤                       |
| SagaScripts/npcs/Hod_f01/Mailboxes/KafraMailBoxes.cs                 | 定义了角色NPC与玩家之间的邮件交互功能和处理       |
| SagaScripts/npcs/Hod_f01/MapItems/MapItems.cs                        | 定义了地图中各种物体的属性和行为                  |
| SagaScripts/npcs/Hod_f01/QuestBoards/MissionBoard.cs                 | 定义了任务面板的属性和行为                        |
| SagaScripts/npcs/Hod_f01/Shops/Averro.cs                             | 定义了NPC商店Averro的交易和功能                    |
| SagaScripts/npcs/Hod_f01/Shops/Klaret.cs                             | 定义了NPC商店Klaret的交易和任务奖励                |
| SagaScripts/npcs/Hod_f01/Shops/Misha.cs                              | 定义了NPC商店Misha的交易和任务处理逻辑             |
| SagaScripts/npcs/Hod_f01/Warpers/MartinJay.cs                        | 定义了NPC角色Martin Jay的传送和交互功能             |
| SagaScripts/npcs/Hod_f01/Warpers/ErskineLyndon.cs                    | 定义了NPC角色Erskine Lyndon的传送和交互功能        |
| SagaScripts/npcs/Hod_f01/Warpers/ChrisSeidel.cs                      | 定义了NPC角色Chris Seidel的传送和交互功能          |
| SagaScripts/npcs/Hod_f01/Skillmaster/Miroslav.cs                      | 定义了NPC角色Miroslav的技能训练和交互功能           |
| SagaScripts/npcs/cog_f01_02/Sneaker.cs                               | 定义了NPC角色Sneaker的行为和交互                   |
| SagaScripts/npcs/cog_f01_02/Heisude.cs                               | 定义了NPC角色Heisude的行为和交互                   |
| SagaScripts/npcs/cog_f01_02/Sef.cs | 实现了游戏角色NPC "Sef Coward" 的任务处理和对话功能。 |
| SagaScripts/npcs/cog_f01_02/Hanna.cs | 实现了游戏角色NPC "Hanna" 的每日对话功能。 |
| SagaScripts/npcs/cog_f01_02/Maien.cs | 实现了游戏角色NPC "Maien" 的初始化和对话功能。 |
| SagaScripts/npcs/cog_f01_02/Jacques.cs | 定义了游戏角色NPC "Jacques" 的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_02/Yan.cs | 实现了游戏角色NPC "Yan" 的对话和交互功能。 |
| SagaScripts/npcs/cog_f01_02/Berickson.cs | 实现了游戏角色NPC "Berickson" 的初始化和对话按钮功能。 |
| SagaScripts/npcs/cog_f01_02/Tobi.cs | 实现了游戏角色NPC "Tobi Hull" 的初始化和对话触发功能。 |
| SagaScripts/npcs/cog_f01_02/Emiel.cs | 实现了游戏角色NPC "Emiel" 的初始化和对话按钮功能。 |
| SagaScripts/npcs/cog_f01_02/Ireyneal.cs | 实现了游戏角色NPC "Ireyneal" 的交互、任务触发和奖励功能。 |
| SagaScripts/npcs/cog_f01_02/Fabian.cs | 实现了游戏角色NPC "Fabian" 的初始化和按钮点击响应功能。 |
| SagaScripts/npcs/cog_f01_02/Evy.cs | 实现了游戏角色NPC "Evy" 的初始化和对话按钮功能。 |
| SagaScripts/npcs/cog_f01_02/Seberin.cs | 实现了游戏角色NPC "Seberin" 的初始化和对话按钮功能。 |
| SagaScripts/npcs/cog_f01_02/Moritz.cs | 实现了游戏角色NPC "Moritz Blauvelt" 的对话、任务触发和奖励功能。 |
| SagaScripts/npcs/cog_f01_02/Edmund.cs | 实现了游戏角色NPC "Edmund" 的初始化和对话按钮功能。 |
| SagaScripts/npcs/cog_f01_02/Alef.cs | 实现了游戏角色NPC "Alef" 的初始化和对话功能。 |
| SagaScripts/npcs/cog_f01_02/Oliver.cs | 实现了游戏角色NPC "Oliver" 的初始化和对话按钮功能。 |
| SagaScripts/npcs/cog_f01_02/Ruud.cs   | 实现游戏中角色NPC Ruud 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f01_02/Benjei.cs | 实现游戏中角色NPC Benjei 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f01_02/Quill.cs  | 实现游戏中角色NPC Quill 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f01_02/Mailboxes/MailBox.cs | 实现游戏中邮箱 MailBox 的初始化和消息处理功能。             |
| SagaScripts/npcs/cog_f01_02/Mailboxes/KafraMailBoxes.cs | 实现游戏中邮局邮箱 KafraMailBox 的初始化和消息处理功能。      |
| SagaScripts/npcs/cog_f01_02/MapItems/MapItems.cs | 实现游戏中地图物品的初始化和相关操作功能。                     |
| SagaScripts/npcs/cog_f01_02/QuestBoards/MissionBoard.cs | 实现游戏中任务公告板的初始化和任务处理功能。                 |
| SagaScripts/npcs/cog_f01_02/Shops/Dereck.cs | 实现游戏中商店 NPC Dereck 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f01_02/Shops/Gretchel.cs | 实现游戏中商店 NPC Gretchel 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f01_02/Warpers/BenjaminMeier.cs | 实现游戏中传送 NPC Benjamin Meier 的初始化、对话、交互和传送功能。 |
| SagaScripts/npcs/Prt_f03/Glasshood.cs | 实现游戏中角色NPC Glasshood 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f03/Parios.cs   | 实现游戏中角色NPC Parios 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f03/Warpers/BillSlinger.cs | 实现游戏中传送 NPC BillSlinger 的初始化、对话、交互和传送功能。 |
| SagaScripts/npcs/Prt_f03/Warpers/BenjaminMeier.cs | 实现游戏中传送 NPC Benjamin Meier 的初始化、对话、交互和传送功能。 |
| SagaScripts/npcs/Prt_f03/Skillmaster/Thara.cs | 实现游戏中技能大师 NPC Thara 的初始化、对话、交互、技能学习和技能重置等功能。 |
| SagaScripts/npcs/Prt_f04/Kuno.cs      | 实现游戏中角色NPC Kuno 的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f04/Shantos.cs            | 实现了游戏中Shantos NPC的初始化、对话、任务触发和奖励功能   |
| SagaScripts/npcs/Prt_f04/Arno.cs               | 实现了游戏中Arno NPC的初始化、对话、任务触发和奖励功能      |
| SagaScripts/npcs/Prt_f04/Rufus.cs              | 实现了游戏中Rufus NPC的初始化、对话、任务触发和奖励功能     |
| SagaScripts/npcs/Prt_f04/Mailboxes/KafraMailBoxes.cs | 实现了游戏中凯夫拉邮箱的功能，包括邮箱的位置和交互         |
| SagaScripts/npcs/Prt_f04/MapItems.cs           | 实现了游戏中地图物品的初始化和交互功能                    |
| SagaScripts/npcs/Prt_f04/QuestBoards/MissionBoard.cs | 实现了游戏中任务板的初始化和任务接受功能                    |
| SagaScripts/npcs/Prt_f04/Warpers/NicholasSid.cs  | 实现了游戏中NicholasSid角色的初始化和交互功能               |
| SagaScripts/npcs/Prt_f04/Warpers/CymonLucy.cs   | 实现了游戏中CymonLucy角色的初始化和交互功能                |
| SagaScripts/npcs/Prt_f04/Warpers/OliverGraf.cs  | 实现了游戏中OliverGraf角色的初始化和交互功能               |
| SagaScripts/npcs/Prt_f04/Warpers/RodrigoDiaz.cs | 实现了游戏中RodrigoDiaz角色的初始化和交互功能              |
| SagaScripts/npcs/Prt_f04/Skillmaster/Thara.cs   | 实现了游戏中技能大师Thara角色的初始化和交互功能            |
| SagaScripts/npcs/Hod_d02/LentzBartul.cs        | 实现了游戏中LentzBartulNPC的初始化和交互功能                |
| SagaScripts/npcs/Hod_d02/Shops/CorinaOrgden.cs | 实现了游戏中CorinaOrgdenNPC的商店功能                      |
| SagaScripts/npcs/cog_f01_01/Silvia.cs         | 实现了游戏中Silvia NPC角色的初始化和交互功能               |
| SagaScripts/npcs/cog_f01_01/Claus.cs          | 实现了游戏中Claus NPC角色的初始化和交互功能                |
| SagaScripts/npcs/cog_f01_01/Otto.cs           | 实现了游戏中Otto NPC角色的初始化和交互功能                 |
| SagaScripts/npcs/cog_f01_01/Mikel.cs                           | 实现了一个NPC角色的初始化和交互功能       |
| SagaScripts/npcs/cog_f01_01/Lungberk.cs                        | 实现了另一个NPC角色的初始化和交互功能     |
| SagaScripts/npcs/cog_f01_01/BenjaminMeier.cs                   | 实现了NPC角色的初始化、对话和任务触发功能 |
| SagaScripts/npcs/cog_f01_01/Rita.cs                            | 实现了NPC角色的对话和交互功能             |
| SagaScripts/npcs/cog_f01_01/JojeffHofman.cs                    | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Tilo.cs                            | 实现了NPC角色的初始化和交互功能           |
| SagaScripts/npcs/cog_f01_01/Bruger.cs                          | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Rossen.cs                          | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Heidi.cs                           | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/HeinzSchtufelt.cs                  | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Pretan.cs                          | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Artnaf.cs                          | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Alix.cs                            | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Anche.cs                           | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Yosef.cs                           | 实现了NPC角色的初始化和交互功能           |
| SagaScripts/npcs/cog_f01_01/Mastis.cs                          | 实现了NPC角色的初始化、对话和交互功能     |
| SagaScripts/npcs/cog_f01_01/Chest.cs | 定义了一个Chest类，继承自Npc类，用于实现游戏中的宝箱角色的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_01/Holstein.cs | 定义了一个Holstein类，继承自Npc类，用于实现游戏中的Holstein角色的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_01/Mailboxes/MailBox.cs | 定义了一个MailBox类，继承自MapItem类，用于实现游戏中的邮局信箱角色的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_01/Mailboxes/KafraMailBoxes.cs | 定义了几个邮局信箱类，分别对应不同的位置，用于实现游戏中的邮局信箱角色的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_01/MapItems/MapItems.cs | 定义了多个地图物品的初始化数据，用于丰富游戏地图中的物品和交互体验。 |
| SagaScripts/npcs/cog_f01_01/QuestBoards/MissionBoard.cs | 定义了几个任务板类，用于实现游戏中的任务板角色的初始化和任务触发功能。 |
| SagaScripts/npcs/cog_f01_01/Shops/Chayenne.cs | 定义了一个Chayenne类，继承自Npc类，用于实现游戏中的商店角色的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_01/Skillmaster/Jurgen.cs | 定义了一个Jurgen类，继承自Npc类，用于实现游戏中的技能大师角色的初始化和交互功能。 |
| SagaScripts/npcs/cog_f01_01/Skillmaster/Alina.cs | 定义了一个Alina类，继承自Npc类，用于实现游戏中的技能大师角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/BrionacJungteibe.cs | 定义了一个BrionacJungteibe类，继承自Npc类，用于实现游戏中的BrionacJungteibe角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/AzothHohenheim.cs | 定义了一个AzothHohenheim类，继承自Npc类，用于实现游戏中的AzothHohenheim角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/LimeSasha.cs | 定义了一个LimeSasha类，继承自Npc类，用于实现游戏中的LimeSasha角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/Warpers/Mel.cs | 定义了一个Mel类，继承自Npc类，用于实现游戏中的传送NPC角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/Warpers/Trianoton.cs | 定义了一个Trianoton类，继承自Npc类，用于实现游戏中的传送NPC角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/Warpers/Pran.cs | 定义了一个Pran类，继承自Npc类，用于实现游戏中的传送NPC角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/Warpers/Ivadel.cs | 定义了一个Ivadel类，继承自Npc类，用于实现游戏中的传送NPC角色的初始化和交互功能。 |
| SagaScripts/npcs/Alf_f02/Skillmaster/EitriVin.cs | 该文件实现了Alf_f02地图上的技能大师NPC角色的初始化、对话、交互和任务触发功能。 |
| SagaScripts/npcs/Custom Scripts/ChiiReset.cs | 该文件是一个自定义脚本，用于重置角色的统计数据。                 |
| SagaScripts/npcs/Ships/CogniToPron.cs | 该文件实现了从Cogni（科格尼）到Pron（普隆）的船只交通功能。           |
| SagaScripts/npcs/Ships/PronToCogni.cs | 该文件实现了从Pron（普隆）到Cogni（科格尼）的船只交通功能。           |
| SagaScripts/npcs/Ships/PronToHode.cs | 该文件实现了从Pron（普隆）到Hode（霍德）的船只交通功能。             |
| SagaScripts/npcs/Ships/HodeToPron.cs | 该文件实现了从Hode（霍德）到Pron（普隆）的船只交通功能。             |
| SagaScripts/npcs/cog_f02/Isidor.cs | 该文件实现了cog_f02地图上的Isidor NPC角色的初始化、对话、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f02/Lucia.cs | 该文件实现了cog_f02地图上的Lucia NPC角色的初始化、对话、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f02/Dieter.cs | 该文件实现了cog_f02地图上的Dieter NPC角色的初始化、对话、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f02/Mailboxes/KafraMailBoxes.cs | 该文件实现了cog_f02地图上的Kafra邮箱功能。                       |
| SagaScripts/npcs/cog_f02/MapItems/MapItems.cs | 该文件实现了cog_f02地图上的地图物品功能。                         |
| SagaScripts/npcs/cog_f02/QuestBoards/MissionBoard.cs | 该文件实现了cog_f02地图上的任务板功能。                           |
| SagaScripts/npcs/cog_f02/Warpers/MattSinclair.cs | 该文件实现了cog_f02地图上的Warpers角色Matt Sinclair的初始化、对话和传送功能。 |
| SagaScripts/npcs/cog_f02/Warpers/BobbyGrant.cs | 该文件实现了cog_f02地图上的Warpers角色Bobby Grant的初始化、对话和传送功能。 |
| SagaScripts/npcs/cog_f02/Skillmaster/Julia.cs | 该文件实现了cog_f02地图上的技能大师NPC角色的初始化、对话、交互和任务触发功能。 |
| SagaScripts/npcs/XmasTrees/1269-Cognito_f02.cs | 该文件实现了1269-Cognito_f02地图上的圣诞树NPC角色的初始化、对话和奖励功能。 |
| SagaScripts/npcs/XmasTrees/1269-Prontera.cs | 实现1269号NPC角色的初始化和交互功能 |
| SagaScripts/npcs/XmasTrees/1269-Hodemimes.cs | 实现1269号NPC角色的初始化和特定对话功能 |
| SagaScripts/npcs/XmasTrees/1269-Alfheim.cs | 实现1269号NPC角色的初始化和特定对话功能 |
| SagaScripts/npcs/TempWarpers/PronToHodem.cs | 实现从Prontera传送到Hodemimes的传送功能 |
| SagaScripts/npcs/TempWarpers/CognToPront.cs | 实现从Cognito传送到Prontera的传送功能 |
| SagaScripts/npcs/TempWarpers/PronToCognito.cs | 实现从Prontera传送到Cognito的传送功能 |
| SagaScripts/npcs/TempWarpers/HodeToPron.cs | 实现从Hodemimes传送到Prontera的传送功能 |
| SagaScripts/npcs/Alf_f03/SeahIconium.cs | 实现特定地图上SeahIconium NPC的初始化和交互功能 |
| SagaScripts/npcs/Alf_f03/Skillmaster/BrueckeWalter.cs | 实现特定地图上BrueckeWalter NPC的初始化和技能交互功能 |
| SagaScripts/npcs/Prt_f02/Sabena.cs | 实现Prt_f02地图上Sabena NPC的初始化、对话和任务功能 |
| SagaScripts/npcs/Prt_f02/Lothair.cs | 实现Prt_f02地图上Lothair NPC的初始化和交互功能 |
| SagaScripts/npcs/Prt_f02/Mitzi.cs | 实现Prt_f02地图上Mitzi NPC的初始化、对话和任务功能 |
| SagaScripts/npcs/Prt_f02/Quadro.cs | 实现Prt_f02地图上Quadro NPC的初始化、对话和任务功能 |
| SagaScripts/npcs/Prt_f02/Henna.cs | 实现Prt_f02地图上Henna NPC的初始化和任务功能 |
| SagaScripts/npcs/Prt_f02/Alment.cs | 实现Prt_f02地图上Alment NPC的初始化、对话和任务功能 |
| SagaScripts/npcs/Prt_f02/Orak.cs | 实现Prt_f02地图上Orak NPC的初始化和交互功能 |
| SagaScripts/npcs/Prt_f02/Hanne.cs        | 初始化、对话和交互功能的NPC角色类。                            |
| SagaScripts/npcs/Prt_f02/Achim.cs        | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Prt_f02/Nernst.cs       | 初始化、按钮点击和任务处理的NPC角色类。                        |
| SagaScripts/npcs/Prt_f02/Mailboxes/KafraMailBoxes.cs | 包含多个邮局信箱类，用于处理信箱操作。                        |
| SagaScripts/npcs/Prt_f02/MapItems/MapItems.cs        | 定义了不同的地图物品类，实现地图物品的初始化和操作。            |
| SagaScripts/npcs/Prt_f02/QuestBoards/MissionBoard.cs   | 定义了多个任务看板类，用于任务的接收和处理。                    |
| SagaScripts/npcs/Prt_f02/Warpers/SamRamon.cs          | 实现传送NPC角色类，可以将玩家传送到指定地点。                  |
| SagaScripts/npcs/Prt_f02/Warpers/JasonQuincy.cs       | 实现传送NPC角色类，可以将玩家传送到指定地点。                  |
| SagaScripts/npcs/Prt_f02/Warpers/DickHenry.cs         | 实现传送NPC角色类，可以将玩家传送到指定地点。                  |
| SagaScripts/npcs/Prt_f02/Skillmaster/Adrian.cs        | 技能训练师NPC角色类，提供玩家角色技能训练相关功能。            |
| SagaScripts/npcs/Hod_f00/Waynedi.cs        | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Hod_f00/Whitney.cs        | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Hod_f00/Aigor.cs          | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Hod_f00/Redick.cs         | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Hod_f00/Sally.cs          | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Hod_f00/Birscha.cs        | 初始化、对话和任务处理的NPC角色类。                            |
| SagaScripts/npcs/Hod_f00/Kwanto.cs | 实现了Kwanto NPC角色的初始化、对话和交互功能。 |
| SagaScripts/npcs/Hod_f00/Cody.cs | 实现了Cody NPC角色的初始化、对话和交互功能，包括任务触发和奖励。 |
| SagaScripts/npcs/Hod_f00/Conrad.cs | 实现了Conrad NPC角色的初始化、对话和交互功能，含有任务触发和商店功能。 |
| SagaScripts/npcs/Hod_f00/KafraMailBoxes.cs | 实现了Kafra邮件箱的功能，用于处理玩家邮件系统。 |
| SagaScripts/npcs/Hod_f00/MapItems.cs | 实现了地图上各种物品的功能，包括初始化、交互等。 |
| SagaScripts/npcs/Hod_f00/MissionBoard.cs | 实现了任务面板的功能，用于显示和处理任务相关的信息。 |
| SagaScripts/npcs/Hod_f00/Sez.cs | 实现了Sez NPC角色的功能，包括每日对话和任务触发等功能。 |
| SagaScripts/npcs/Hod_f00/Noel.cs | 实现了技能大师NPC Noel的功能，包括技能学习和购买相关物品。 |
| SagaScripts/npcs/Prt_f01/Oscar.cs | 实现了Oscar NPC角色的功能，包括对话、任务和商店功能。 |
| SagaScripts/npcs/Prt_f01/Prado.cs | 实现了Prado NPC角色的功能，包括对话、任务和商店功能。 |
| SagaScripts/npcs/Prt_f01/Pelshia.cs | 实现了Pelshia NPC角色的功能，包括对话、任务和商店功能。 |
| SagaScripts/npcs/Prt_f01/Mr.Pitt.cs | 实现了Mr.Pitt NPC角色的功能，包括对话和任务功能。 |
| SagaScripts/npcs/Prt_f01/Monika.cs | 实现了Monika NPC角色的功能，包括对话和任务功能。 |
| SagaScripts/npcs/Prt_f01/Elisa.cs | 实现了Elisa NPC角色的功能，包括对话、任务和商店功能。 |
| SagaScripts/npcs/Prt_f01/Joachim.cs | 实现了Joachim NPC角色的功能，包括对话、任务和商店功能。 |
| SagaScripts/npcs/Prt_f01/Bonifaz.cs | 实现了Bonifaz NPC角色的功能，包括对话和任务功能。 |
| SagaScripts/npcs/Prt_f01/Magnilda.cs | 实现了基于地图的游戏NPC角色系统中的Magnilda角色的初始化、对话、交互和任务触发等功能。 |
| SagaScripts/npcs/Prt_f01/Polix.cs    | 实现了基于地图的游戏NPC角色系统中的Polix角色的初始化、对话、交互和任务触发等功能。    |
| SagaScripts/npcs/Prt_f01/Kurt.cs     | 实现了基于地图的游戏NPC角色系统中的Kurt角色的初始化、对话、交互和任务触发等功能。     |
| SagaScripts/npcs/Prt_f01/Zilbert.cs  | 实现了基于地图的游戏NPC角色系统中的Zilbert角色的初始化、对话、交互和任务触发等功能。  |
| SagaScripts/npcs/Prt_f01/Pikas.cs    | 实现了基于地图的游戏NPC角色系统中的Pikas角色的初始化、对话、交互和任务触发等功能。    |
| SagaScripts/npcs/Prt_f01/Regina.cs   | 实现了基于地图的游戏NPC角色系统中的Regina角色的初始化、对话、交互和任务触发等功能。   |
| SagaScripts/npcs/Prt_f01/Toska.cs    | 实现了基于地图的游戏NPC角色系统中的Toska角色的初始化、对话、交互和任务触发等功能。    |
| SagaScripts/npcs/Prt_f01/Zoschka.cs  | 实现了基于地图的游戏NPC角色系统中的Zoschka角色的初始化、对话、交互和任务触发等功能。  |
| SagaScripts/npcs/Prt_f01/Sophie.cs   | 实现了基于地图的游戏NPC角色系统中的Sophie角色的初始化、对话、交互和任务触发等功能。   |
| SagaScripts/npcs/Prt_f01/Rekard.cs   | 实现了基于地图的游戏NPC角色系统中的Rekard角色的初始化、对话、交互和任务触发等功能。   |
| SagaScripts/npcs/Prt_f01/Paskel.cs   | 实现了基于地图的游戏NPC角色系统中的Paskel角色的初始化、对话、交互和任务触发等功能。   |
| SagaScripts/npcs/Prt_f01/Seraphina.cs | 实现了基于地图的游戏NPC角色系统中的Seraphina角色的初始化、对话、交互和任务触发等功能。 |
| SagaScripts/npcs/Prt_f01/Miu.cs      | 实现了基于地图的游戏NPC角色系统中的Miu角色的初始化、对话、交互和任务触发等功能。      |
| SagaScripts/npcs/Prt_f01/Nikki.cs    | 实现了基于地图的游戏NPC角色系统中的Nikki角色的初始化、对话、交互和任务触发等功能。    |
| SagaScripts/npcs/Prt_f01/Ditrahel.cs | 实现了基于地图的游戏NPC角色系统中的Ditrahel角色的初始化、对话、交互和任务触发等功能。 |
| SagaScripts/npcs/Prt_f01/Binta.cs    | 实现了基于地图的游戏NPC角色系统中的Binta角色的初始化、对话、交互和任务触发等功能。    |
| SagaScripts/npcs/Prt_f01/HolGran.cs | 实现了一个名为HolGran的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Zipu.cs | 实现了一个名为Zipu的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Irma.cs | 实现了一个名为Irma的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Egon.cs | 实现了一个名为Egon的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Vanda.cs | 实现了一个名为Vanda的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Nado.cs | 实现了一个名为Nado的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Mayer.cs | 实现了一个名为Mayer的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Dodd.cs | 实现了一个名为Dodd的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Emma.cs | 实现了一个名为Emma的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Volker.cs | 实现了一个名为Volker的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Anne.cs | 实现了一个名为Anne的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Ludwig.cs | 实现了一个名为Ludwig的NPC角色，具备初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/Prt_f01/Mailboxes/MailBox.cs | 实现了一个名为MailBox的邮筒类，用于处理玩家与邮筒的交互。 |
| SagaScripts/npcs/Prt_f01/Mailboxes/KafraMailBoxes.cs | 实现了KafraMailBoxes类，用于定义多个邮件信箱，每个信箱有不同的功能和位置。 |
| SagaScripts/npcs/Prt_f01/MapItems/MapItems.cs | 定义了游戏地图上的物品类，每个物品有不同的属性和功能。 |
| SagaScripts/npcs/Prt_f01/QuestBoards/MissionBoard.cs | 定义了任务公告板类，用于管理任务的发布和接受。 |
| SagaScripts/npcs/Prt_f01/Shops/Magnet.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Prt_f01/Shops/Mainhared.cs | 实现了游戏中一个特定商店NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理商店商品的功能，增加了玩家购买和出售物品的体验。 |
| SagaScripts/npcs/Prt_f01/Warpers/GaborKlein.cs | 实现了游戏中一个特定传送NPC角色的初始化、对话、交互功能，以及传送玩家到不同地图的功能，方便玩家在游戏世界中移动。 |
| SagaScripts/npcs/Prt_f01/Warpers/Davemaul.cs | 实现了游戏中一个特定传送NPC角色的初始化、对话、交互功能，以及传送玩家到不同地图的功能，方便玩家在游戏世界中移动。 |
| SagaScripts/npcs/Prt_f01/Warpers/JoaquinBaumann.cs | 实现了游戏中一个特定传送NPC角色的初始化、对话、交互功能，以及传送玩家到不同地图的功能，方便玩家在游戏世界中移动。 |
| SagaScripts/npcs/Prt_f01/Warpers/WillhelmHowke.cs | 实现了游戏中一个特定传送NPC角色的初始化、对话、交互功能，以及传送玩家到不同地图的功能，方便玩家在游戏世界中移动。 |
| SagaScripts/npcs/Prt_f01/Warpers/FredyFink.cs | 实现了游戏中一个特定传送NPC角色的初始化、对话、交互功能，以及传送玩家到不同地图的功能，方便玩家在游戏世界中移动。 |
| SagaScripts/npcs/Prt_f01/Skillmaster/Heinrich.cs | 实现了游戏中一个特定技能大师NPC角色的初始化、对话、交互功能，以及技能学习和更新的功能，提供了玩家技能系统的支持。 |
| SagaScripts/npcs/Prt_f01/Skillmaster/Adrian.cs | 实现了游戏中一个特定技能大师NPC角色的初始化、对话、交互功能，以及技能学习和更新的功能，提供了玩家技能系统的支持。 |
| SagaScripts/npcs/Alf_f01_t/Eglon1.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/NetyrRid.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/Eglon7.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/LetteEir.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/MigoAlfred.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/WittMaxen.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/Eglon3.cs | 实现了游戏中一个特定NPC角色的初始化、对话、交互、任务触发和奖励等功能，以及管理邮筒、地图物品和任务公告板等辅助功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/Alf_f01_t/Hozent.cs               | 初始化Hozent NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/Siglet.cs               | 初始化Siglet NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/HoondMakkus.cs        | 初始化HoondMakkus NPC角色并设置对话和交互功能                           |
| SagaScripts/npcs/Alf_f01_t/OphelIconium.cs       | 初始化OphelIconium NPC角色并设置对话和交互功能                          |
| SagaScripts/npcs/Alf_f01_t/MessahGath.cs         | 初始化MessahGath NPC角色并设置对话和交互功能                             |
| SagaScripts/npcs/Alf_f01_t/AstorEim.cs              | 初始化AstorEim NPC角色并设置商店、传送和技能大师等功能                  |
| SagaScripts/npcs/Alf_f01_t/Eglon6.cs                  | 初始化Eglon6 NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/AnglachelFalchion.cs | 初始化AnglachelFalchion NPC角色并设置对话和交互功能                 |
| SagaScripts/npcs/Alf_f01_t/ClairLyster.cs            | 初始化ClairLyster NPC角色并设置对话和交互功能                           |
| SagaScripts/npcs/Alf_f01_t/TarosMaskald.cs       | 初始化TarosMaskald NPC角色并设置对话和交互功能                          |
| SagaScripts/npcs/Alf_f01_t/Eglon8.cs                  | 初始化Eglon8 NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/HelgiPhilippus.cs      | 初始化HelgiPhilippus NPC角色并设置对话和交互功能                       |
| SagaScripts/npcs/Alf_f01_t/Eglon5.cs                  | 初始化Eglon5 NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/Eglon2.cs                  | 初始化Eglon2 NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/Eglon4.cs                  | 初始化Eglon4 NPC角色并设置对话和交互功能                                |
| SagaScripts/npcs/Alf_f01_t/Angelinne.cs               | 初始化Angelinne NPC角色并设置对话和交互功能                             |
| SagaScripts/npcs/Alf_f01_t/MeilianLindi.cs                                                        | 实现NPC角色MeilianLindi的初始化、对话、交互、任务触发和奖励等功能 |
| SagaScripts/npcs/Alf_f01_t/HarotSabirine.cs                                                        | 实现NPC角色HarotSabirine的初始化、对话、交互、任务触发和奖励等功能 |
| SagaScripts/npcs/Alf_f01_t/GromwellBartus.cs                                                       | 实现NPC角色GromwellBartus的初始化、对话、交互、任务触发和奖励等功能 |
| SagaScripts/npcs/Alf_f01_t/NokkbiKarl.cs                                                           | 实现NPC角色NokkbiKarl的初始化、对话、交互、任务触发和奖励等功能   |
| SagaScripts/npcs/Alf_f01_t/RaidNifingr.cs                                                          | 实现NPC角色RaidNifingr的商店功能和交互                           |
| SagaScripts/npcs/Alf_f01_t/HugoHelfried.cs                                                         | 实现NPC角色HugoHelfried的商店功能和交互                          |
| SagaScripts/npcs/Alf_f01_t/EliasRasch.cs                                                           | 实现NPC角色EliasRasch的传送功能和交互                           |
| SagaScripts/npcs/Alf_f01_t/NoahStauffer.cs                                                         | 实现NPC角色NoahStauffer的传送功能和交互                         |
| SagaScripts/npcs/Alf_f01_t/RuisLainmeire.cs                                                        | 实现NPC角色RuisLainmeire的技能大师功能和交互                     |
| SagaScripts/npcs/echo_f01/Dubaba.cs                                                               | 实现NPC角色Dubaba的初始化、对话、交互、任务触发和奖励等功能      |
| SagaScripts/npcs/echo_f01/EmmentalCole.cs                                                         | 实现NPC角色EmmentalCole的初始化、对话、交互、任务触发和奖励等功能 |
| SagaScripts/npcs/echo_f01/NannaEtan.cs                                                            | 实现NPC角色NannaEtan的初始化、对话、交互、任务触发和奖励等功能   |
| SagaScripts/npcs/echo_f01/KareemAbdul.cs                                                          | 实现NPC角色KareemAbdul的初始化、对话、交互、任务触发和奖励等功能  |
| SagaScripts/npcs/echo_f01/MysteriousCat.cs                                                        | 实现NPC角色MysteriousCat的初始化、对话、交互、任务触发和奖励等功能 |
| SagaScripts/npcs/echo_f01/Pablo.cs                                                                | 实现NPC角色Pablo的初始化、对话、交互、任务触发和奖励等功能       |
| SagaScripts/npcs/echo_f01/LatziYobb.cs                                                            | 实现NPC角色LatziYobb的初始化、对话、交互、任务触发和奖励等功能    |
| SagaScripts/npcs/echo_f01/PritzLeodolf.cs | 初始化和管理NPC角色PritzLeodolf的功能 |
| SagaScripts/npcs/echo_f01/Irpa.cs | 初始化和管理NPC角色Irpa的功能 |
| SagaScripts/npcs/echo_f01/Roy.cs | 初始化和管理NPC角色Roy的功能 |
| SagaScripts/npcs/echo_f01/LattiYobb.cs | 初始化和管理NPC角色LattiYobb的功能 |
| SagaScripts/npcs/echo_f01/Yordi.cs | 初始化和管理NPC角色Yordi的功能 |
| SagaScripts/npcs/echo_f01/VictorHajelm.cs | 初始化和管理NPC角色VictorHajelm的功能 |
| SagaScripts/npcs/echo_f01/Konze.cs | 初始化和管理NPC角色Konze的功能 |
| SagaScripts/npcs/echo_f01/Gogonyak.cs | 初始化和管理NPC角色Gogonyak的功能 |
| SagaScripts/npcs/echo_f01/NegusTradjie.cs | 管理商店角色NegusTradji的功能 |
| SagaScripts/npcs/echo_f01/MulderLouth.cs | 管理传送角色MulderLouth的功能 |
| SagaScripts/npcs/echo_f01/IvanMoulton.cs | 管理传送角色IvanMoulton的功能 |
| SagaScripts/npcs/echo_f01/EmileSkinner.cs | 初始化和管理NPC角色EmileSkinner的功能 |
| SagaScripts/npcs/echo_f01/Ercert.cs | 初始化和管理技能大师NPC角色Ercert的功能 |
| SagaScripts/npcs/Hod_f02/Mann.cs | 初始化和管理NPC角色Mann的功能 |
| SagaScripts/npcs/Hod_f02/Sill.cs | 初始化和管理NPC角色Sill的功能 |
| SagaScripts/npcs/Hod_f02/Teos.cs | 初始化和管理NPC角色Teos的功能 |
| SagaScripts/npcs/Hod_f02/Donas.cs               | 定义游戏中的NPC Donas，实现初始化、对话和交互等功能             |
| SagaScripts/npcs/Hod_f02/Dunstan.cs         | 定义游戏中的NPC Dunstan，实现初始化和按钮点击等功能             |
| SagaScripts/npcs/Hod_f02/Mailboxes/KafraMailBoxes.cs | 定义游戏中的Kafra邮箱，包括初始化和存储邮件等功能                 |
| SagaScripts/npcs/Hod_f02/MapItems/MapItems.cs          | 定义游戏中的地图物品，包括初始化和位置信息等功能                 |
| SagaScripts/npcs/Hod_f02/QuestBoards/MissionBoard.cs | 定义游戏中的任务面板，包括任务初始化和按钮点击等功能             |
| SagaScripts/npcs/Hod_f02/Warpers/KarleKohler.cs        | 定义游戏中的传送NPC KarleKohler，实现初始化和传送功能             |
| SagaScripts/npcs/Hod_f02/Warpers/MartinJay.cs          | 定义游戏中的传送NPC MartinJay，实现初始化和传送功能               |
| SagaScripts/npcs/Hod_f02/Warpers/XenoMiller.cs         | 定义游戏中的传送NPC XenoMiller，实现初始化和传送功能               |
| SagaScripts/npcs/Hod_f02/Warpers/FrankBurbley.cs       | 定义游戏中的传送NPC FrankBurbley，实现初始化和传送功能             |
| SagaScripts/npcs/Hod_f02/Skillmaster/Riam.cs          | 定义游戏中的技能大师NPC Riam，实现初始化和技能奖励功能             |
| SagaScripts/npcs/Startzone/Echlo.cs        | 定义游戏开始地图的NPC Echlo，实现与玩家的对话功能                 |
| SagaScripts/npcs/Startzone/Rein.cs         | 定义游戏开始地图的NPC Rein，实现初始化、任务和奖励等功能         |
| SagaScripts/npcs/Startzone/Dein.cs          | 定义游戏开始地图的NPC Dein，实现初始化、对话和任务等功能         |
| SagaScripts/npcs/Startzone/MapItems/MapItems.cs           | 定义游戏开始地图的地图物品，包括初始化和位置信息等功能               |
| SagaScripts/npcs/Startzone/Warpers/RaulDietrich.cs     | 定义游戏开始地图的传送NPC RaulDietrich，实现初始化和传送功能       |
| SagaScripts/npcs/Startzone/Warpers/TiboPascal.cs       | 定义游戏开始地图的传送NPC TiboPascal，实现初始化和传送功能           |
| SagaScripts/npcs/cog_f03/Sandor.cs | 实现了NPC角色Sandor的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f03/Aili.cs | 实现了NPC角色Aili的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f03/Lia.cs | 实现了NPC角色Lia的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f03/Mark.cs | 实现了NPC角色Mark的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f03/Binta.cs | 实现了NPC角色Binta的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f03/KafraMailBoxes.cs | 管理商店、传送和技能大师等特定NPC角色的功能，增强了玩家与NPC的交互体验。 |
| SagaScripts/npcs/cog_f03/MapItems.cs | 实现了在地图上放置多个物品的位置信息，增强了玩家与物品的交互体验。 |
| SagaScripts/npcs/cog_f03/MissionBoard.cs | 实现了任务板的功能，提供了任务信息和交互功能。 |
| SagaScripts/npcs/cog_f03/ChesterCook.cs | 实现了NPC角色ChesterCook的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/npcs/cog_f03/Gerad.cs | 实现了NPC角色Gerad的初始化、对话、交互、任务触发和奖励等功能。 |
| SagaScripts/Properties/AssemblyInfo.cs | 设置程序集的一些信息，如名称、描述、公司、版权等。 |
| SagaScripts/Scenario/Scenario.cs | 根据地图和角色变化执行不同的逻辑操作，增强了玩家与游戏环境的交互体验。 |
| SagaScripts/SagaScripts_vs2008.csproj | 构建SagaScripts库项目的一个项目文件。 |
| SagaScripts/SagaScripts.csproj | 构建SagaScripts库项目的一个项目文件。 |


### SagaMap
| 文件                                    | 功能                                   |
| ---------------------------------------- | -------------------------------------- |
| SagaMap/SagaMap_vs2008.csproj | 一个用于管理和组织Saga游戏中不同职业的技能类型、角色事件和任务的C#控制台应用程序项目。 |
| SagaMap/SagaMap.csproj        | 一个用于处理与地图相关的操作，包括角色移动、技能施放和任务完成等功能的C#控制台应用程序项目。 |
| SagaMap/Map.cs                          | 定义地图对象及相关属性和行为              |
| SagaMap/HeightMap.cs                    | 实现处理地图高度数据的功能                |
| SagaMap/AtCommand.cs                   | 处理各种命令的方法                         |
| SagaMap/MapServer.cs                    | 跟踪并响应用户登录和操作的地图服务器      |
| --- | --- |
| SagaMap/Config/MapConfig.cs           | 读取和设置地图服务器的配置信息              |
| SagaMap/Config/Config.cs                 | 存储和操作一些配置信息                    |
| --- | --- |
| SagaMap/Manager/ExperienceManager.cs | 管理玩家经验值的相关功能                  |
| SagaMap/Manager/MapManager.cs         | 管理地图对象和相关信息                     |
| SagaMap/Manager/PortalManager.cs    | 管理传送门对象和相关功能                   |
| SagaMap/Manager/MobFactory.cs        | 管理怪物对象的生成和相关功能                 |
| SagaMap/Manager/ScriptManager.cs      | 加载和管理脚本文件的功能                   |
| SagaMap/Manager/MapClientManager.cs | 管理地图客户端连接和操作                   |
| --- | --- |
| SagaMap/Tasks/PCTasks/LPReduction.cs | 处理角色生命力(LP)减少的任务              |
| SagaMap/Tasks/PCTasks/AutoSave.cs    | 定时自动保存角色数据的任务                |
| SagaMap/Tasks/PCTasks/PassiveSkillStatus.cs | 管理被动技能状态的任务            |
| SagaMap/Tasks/PCTasks/Regeneration.cs | 处理角色生命值和体力值的恢复任务           |
| SagaMap/Tasks/PCTasks/OxygenUsage.cs | 处理玩家角色使用氧气的逻辑 |
| SagaMap/Tasks/MobTasks/DeleteCorpse.cs | 删除怪物尸体的任务 |
| SagaMap/Tasks/MobTasks/SpawnOnce.cs | 在指定时间间隔内生成怪物的任务 |
| SagaMap/Tasks/MobTasks/MobAI.cs | 管理怪物的AI行为的任务 |
| SagaMap/Tasks/MobTasks/MobAttack.cs | 处理怪物发动攻击的逻辑 |
| SagaMap/Tasks/MobTasks/SpawnMobs.cs | 生成怪物的任务 |
| SagaMap/Tasks/MobTasks/Move.cs | 处理角色移动的AI命令 |
| SagaMap/Tasks/MobTasks/Attack.cs | 处理角色攻击的AI命令 |
| SagaMap/Tasks/MobTasks/IAICommand.cs | 定义AI命令的通用方法和属性的接口 |
| SagaMap/Tasks/MobTasks/Chase.cs | 处理角色追捕的AI命令 |
| SagaMap/Tasks/ScriptingTasks/PotionHeal.cs | 处理角色使用药水恢复的任务 |
| SagaMap/Tasks/ScriptingTasks/ShipService.cs | 处理船只服务的任务 |
| SagaMap/Tasks/SystemTasks/DynamicWeather.cs | 控制动态天气的任务 |
| SagaMap/Tasks/SystemTasks/GameTime.cs | 处理游戏时间逻辑的任务 |
| SagaMap/Tasks/SystemTasks/CheckHeartbeat.cs | 检查客户端心跳的任务 |
| --- | --- |
| SagaMap/Packets/Client/GwLogout.cs | 发送玩家注销到服务器的客户端数据包 |
| SagaMap/Packets/Client/A - Shortcuts/DelShortcut.cs | 实现删除快捷方式的客户端数据包处理 |
| SagaMap/Packets/Client/A - Shortcuts/AddShortcut.cs | 实现添加快捷方式的客户端数据包处理 |
| SagaMap/Packets/Client/8 - Trade/GetTradeListConfirm.cs | 处理客户端发送的交易列表确认信息 |
| SagaMap/Packets/Client/8 - Trade/GetTradeMoney.cs | 处理客户端发送的交易货币信息 |
| SagaMap/Packets/Client/8 - Trade/GetTrade.cs | 处理客户端发送的交易请求信息 |
| SagaMap/Packets/Client/8 - Trade/GetTradeOther.cs | 处理客户端发送的其他交易相关信息 |
| SagaMap/Packets/Client/8 - Trade/GetTradeCancel.cs | 处理客户端发送的交易取消请求 |
| SagaMap/Packets/Client/8 - Trade/GetTradeConfirm.cs | 处理客户端发送的交易确认请求 |
| SagaMap/Packets/Client/8 - Trade/GetTradeItem.cs | 处理客户端发送的交易物品信息 |
| SagaMap/Packets/Client/FE - Misc/Heartbeat.cs | 处理心跳包的类 |
| SagaMap/Packets/Client/12 - Friendlist/UnRegisterBlacklistChar.cs | 处理取消黑名单好友请求 |
| SagaMap/Packets/Client/12 - Friendlist/RegisterBlacklistChar.cs | 处理添加黑名单好友请求 |
| SagaMap/Packets/Client/12 - Friendlist/RefreshBlacklist.cs | 处理刷新黑名单好友列表请求 |
| SagaMap/Packets/Client/12 - Friendlist/RegisterFriendlistChar.cs | 处理添加好友请求 |
| SagaMap/Packets/Client/12 - Friendlist/UnRegisterFriendlistChar.cs | 处理删除好友请求 |
| SagaMap/Packets/Client/12 - Friendlist/RefreshFriendlist.cs | 处理刷新好友列表请求 |
| SagaMap.Packets.Client.4 - Chat.GetWhisper.cs             | 处理客户端发送的私聊消息                         |
| SagaMap.Packets.Client.4 - Chat.GetChat.cs               | 处理客户端发送的聊天消息                         |
| SagaMap.Packets.Client.F - Market.MarketDeleteItem.cs     | 处理从市场删除物品的请求                         |
| SagaMap.Packets.Client.F - Market.MarketGetComment.cs     | 处理从市场获取评论的请求                         |
| SagaMap.Packets.Client.F - Market.MarketSearch.cs         | 处理从市场搜索物品的请求                         |
| SagaMap.Packets.Client.F - Market.MarketOwnItem.cs        | 处理客户端发送的市场物品自主交易请求                 |
| SagaMap.Packets.Client.F - Market.MarketBuyItem.cs        | 处理客户端购买市场物品的请求                       |
| SagaMap.Packets.Client.F - Market.MarketUpdateComment.cs  | 处理客户端更新市场评论的请求                       |
| SagaMap.Packets.Client.F - Market.MarketRegister.cs       | 处理客户端注册市场的请求                           |
| SagaMap.Packets.Client.F - Market.MarketGetMessage.cs     | 处理从市场获取消息的请求                         |
| SagaMap.Packets.Client.9 - Skill.SetSpecialSkill.cs       | 处理设置特殊技能的请求                           |
| SagaMap.Packets.Client.9 - Skill.WantSetSpeciality.cs     | 处理客户端发送的设置特殊技能的请求                 |
| SagaMap.Packets.Client.9 - Skill.SkillCast.cs             | 处理释放技能的请求                               |
| SagaMap.Packets.Client.9 - Skill.RemoveSpecialSkill.cs    | 处理删除特殊技能的请求                           |
| SagaMap.Packets.Client.9 - Skill.SkillAddSpecial.cs       | 处理添加特殊技能的请求                           |
| SagaMap.Packets.Client.9 - Skill.UseOffensiveSkill.cs     | 处理使用攻击技能的请求                           |
| SagaMap/Packets/Client/9 - Skill/SkillToggle.cs       | 处理客户端技能切换数据包的功能                                 |
| SagaMap/Packets/Client/9 - Skill/SkillCastCancel.cs   | 处理客户端技能施放取消数据包的功能                             |
| SagaMap/Packets/Client/9 - Skill/ItemToggle.cs        | 处理客户端道具切换数据包的功能                                 |
| SagaMap/Packets/Client/1,2 - Login/SendGUID.cs         | 处理客户端GUID发送数据包的功能                                 |
| SagaMap/Packets/Client/1,2 - Login/SendKey.cs          | 处理客户端密钥发送数据包的功能                                 |
| SagaMap/Packets/Client/1,2 - Login/SendIdentity.cs     | 处理客户端身份验证数据包的功能                                 |
| SagaMap/Packets/Client/11 - Screenshot/TakeScreenShot.cs | 处理客户端截屏请求数据包的功能                                 |
| SagaMap/Packets/Client/C - Mail/GetOutMail.cs          | 处理客户端获取已发送邮件数据包的功能                           |
| SagaMap/Packets/Client/C - Mail/GetMailItem.cs         | 处理客户端获取邮件物品数据包的功能                             |
| SagaMap/Packets/Client/C - Mail/MailSend.cs            | 处理客户端发送邮件数据包的功能                                 |
| SagaMap/Packets/Client/C - Mail/GetInbox.cs            | 处理客户端获取收件箱数据包的功能                               |
| SagaMap/Packets/Client/C - Mail/GetMail.cs              | 处理客户端获取邮件数据包的功能                                 |
| SagaMap/Packets/Client/C - Mail/MailCancel.cs           | 处理客户端取消邮件数据包的功能                                 |
| SagaMap/Packets/Client/C - Mail/MailDelete.cs           | 处理客户端删除邮件数据包的功能                                 |
| SagaMap/Packets/Client/C - Mail/GetMailZeny.cs          | 处理客户端获取邮件金币数据包的功能                             |
| SagaMap/Packets/Client/C - Mail/GetOutbox.cs            | 处理客户端获取已发送邮件箱数据包的功能                         |
| SagaMap.Packets.Client.7 - Quest.QuestRewardChoice.cs | 处理任务奖励选择的客户端数据包。 |
| SagaMap.Packets.Client.7 - Quest.QuestCompleted.cs | 处理任务完成的客户端数据包。 |
| SagaMap.Packets.Client.7 - Quest.QuestConfirm.cs | 处理任务确认的客户端数据包。 |
| SagaMap.Packets.Client.7 - Quest.QuestConfirmCancel.cs | 处理任务确认取消的客户端数据包。 |
| SagaMap.Packets.Client.7 - Quest.WantQuestGroupList.cs | 处理请求任务组列表的客户端数据包。 |
| SagaMap.Packets.Client.E - Party.PartyMode.cs | 处理队伍模式设置的客户端数据包。 |
| SagaMap.Packets.Client.E - Party.InviteCancel.cs | 处理队伍邀请取消的客户端数据包。 |
| SagaMap.Packets.Client.E - Party.PartyKick.cs | 处理踢出队伍成员的客户端数据包。 |
| SagaMap.Packets.Client.E - Party.PartyAccept.cs | 处理接受队伍邀请的客户端数据包。 |
| SagaMap.Packets.Client.E - Party.PartyQuit.cs | 处理离开队伍的客户端数据包。 |
| SagaMap.Packets.Client.E - Party.PartyInvite.cs | 处理发送队伍邀请的客户端数据包。 |
| SagaMap.Packets.Client.3 - Map.JobChange.cs | 处理角色职业改变的客户端数据包。 |
| SagaMap.Packets.Client.3 - Map.DiveUp.cs | 处理升降天空的客户端数据包。 |
| SagaMap.Packets.Client.3 - Map.SendMapLoaded.cs | 处理地图加载完成的客户端数据包。 |
| SagaMap.Packets.Client.3 - Map.SendUsePortal.cs | 处理使用传送门的客户端数据包。 |
| SagaMap.Packets.Client.3 - Map.SendChangeState.cs | 处理状态改变的客户端数据包。 |
| SagaMap/Packets/Client/3 - Map/SendJump.cs              | 处理客户端发送的跳跃请求                                  |
| SagaMap/Packets/Client/3 - Map/SendHomePoint.cs         | 处理客户端发送的家点请求                                  |
| SagaMap/Packets/Client/3 - Map/SendMoveStop.cs          | 处理客户端发送的停止移动请求                              |
| SagaMap/Packets/Client/3 - Map/SendFall.cs              | 处理客户端发送的下落请求                                  |
| SagaMap/Packets/Client/3 - Map/JobChangeCosts.cs        | 处理客户端发送的职业变更花费请求                          |
| SagaMap/Packets/Client/3 - Map/DiveDown.cs              | 处理客户端发送的潜水请求                                  |
| SagaMap/Packets/Client/3 - Map/SendDemandMapID.cs       | 处理客户端请求连接地图服务器ID的请求                       |
| SagaMap/Packets/Client/3 - Map/SendYaw.cs               | 处理客户端发送的偏航请求                                  |
| SagaMap/Packets/Client/3 - Map/SendMoveStart.cs         | 处理客户端发送的开始移动请求                              |
| SagaMap/Packets/Client/3 - Map/GetStatUpdate.cs         | 处理客户端发送的玩家统计数据更新请求                      |
| SagaMap/Packets/Client/6 - NPC and Battle/NPCShopSell.cs | 处理客户端发送的NPC商店出售物品请求                        |
| SagaMap/Packets/Client/6 - NPC and Battle/SupplyExchange.cs | 处理客户端发送的物资交换请求                          |
| SagaMap/Packets/Client/6 - NPC and Battle/NPCDropList.cs | 处理客户端发送的NPC掉落列表请求                            |
| SagaMap/Packets/Client/6 - NPC and Battle/LeaveNPC.cs    | 处理客户端发送的离开NPC请求                               |
| SagaMap/Packets/Client/6 - NPC and Battle/NPCMenu.cs     | 处理客户端发送的与NPC的交互菜单请求                        |
| SagaMap/Packets/Client/6 - NPC and Battle/DropSelect.cs  | 处理客户端发送的选取掉落物品请求                            |
| SagaMap/Packets/Client/GetSelectButton.cs | 处理获取选择按钮的操作 |
| SagaMap/Packets/Client/NPCPersonalRequest.cs | 处理NPC个人请求数据包 |
| SagaMap/Packets/Client/NPCChat.cs | 处理NPC聊天交互数据包 |
| SagaMap/Packets/Client/NPCShopBuy.cs | 处理NPC商店购买数据包 |
| SagaMap/Packets/Client/GetHateInfo.cs | 处理获取敌对信息的操作 |
| SagaMap/Packets/Client/GetTargetCancel.cs | 处理取消目标选择的操作 |
| SagaMap/Packets/Client/CorpseCleared.cs | 处理尸体清理操作 |
| SagaMap/Packets/Client/Warp.cs | 处理传送操作 |
| SagaMap/Packets/Client/SupplySelect.cs | 处理补给选择操作 |
| SagaMap/Packets/Client/GetTargetAttribute.cs | 处理获取目标属性的操作 |
| SagaMap/Packets/Client/WeaponUpgrade.cs | 处理武器升级操作 |
| SagaMap/Packets/Client/SendWeaponSwitch.cs | 处理发送武器切换的操作 |
| SagaMap/Packets/Client/DeleteItem.cs | 处理删除物品的操作 |
| SagaMap/Packets/Client/SortInvList.cs | 处理物品列表排序操作 |
| SagaMap/Packets/Client/RepaireEquip.cs | 处理修复装备操作 |
| SagaMap/Packets/Client/MoveItem.cs | 处理移动物品操作 |
| SagaMap/Packets/Client/5 - Items/UseMap.cs              | 处理客户端发送的使用地图的请求                           |
| SagaMap/Packets/Client/5 - Items/WeaponAuge.cs           | 处理客户端发送的武器槽位的请求                           |
| SagaMap/Packets/Client/5 - Items/SendWeaponMove.cs       | 处理客户端发送的移动武器的请求                           |
| SagaMap/Packets/Client/5 - Items/GetUseDye.cs            | 处理客户端发送的使用染料的请求                           |
| --- | --- |
| SagaMap/Packets/Server/ClientKick.cs           | 实现将客户端踢出游戏的功能                           |
| SagaMap/Packets/Server/GenericPacket.cs        | 实现通用的服务器数据包类                           |
| --- | --- |
| SagaMap/Packets/Server/9 - Skills/SendBookList.cs          | 处理服务器发送的技能书列表信息                          |
| SagaMap/Packets/Server/9 - Skills/SetSpecialSkill.cs      | 处理服务器发送的设置特殊技能的请求                           |
| SagaMap/Packets/Server/9 - Skills/OffensiveSkill.cs       | 处理服务器发送的攻击技能的请求                           |
| SagaMap/Packets/Server/9 - Skills/ItemActive.cs            | 处理服务器发送的使用物品的请求                           |
| SagaMap/Packets/Server/9 - Skills/SpecialSkill.cs         | 处理服务器发送的特殊技能的请求                           |
| SagaMap/Packets/Server/9 - Skills/SkillAdd.cs             | 处理服务器发送的添加技能的请求                           |
| SagaMap/Packets/Server/9 - Skills/OffensiveSkillFailed.cs | 处理服务器发送的攻击技能失败的请求                           |
| SagaMap/Packets/Server/9 - Skills/LivingSkill.cs          | 处理服务器发送的生活技能信息                          |
| SagaMap/Packets/Server/9 - Skills/SkillCast.cs            | 处理服务器发送的技能施放的请求                           |
| SagaMap/Packets/Server/9 - Skills/SetSpecialityConfirm.cs | 处理服务器发送的设置特殊技能确认的请求                         |
| SagaMap/Packets/Server/9 - Skills/RemoveSpecialSkill.cs | 构建移除特殊技能的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SkillEffect.cs | 构建技能效果的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/BattleSkill.cs | 构建战斗技能的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SkillToggle.cs | 构建技能开关的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SendSpecialSkills.cs | 构建发送特殊技能的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SkillLearned.cs | 构建发送技能学习信息的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SkillDelete.cs | 构建发送技能删除的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SkillEXP.cs | 构建发送技能经验的服务器数据包 |
| SagaMap/Packets/Server/9 - Skills/SkillCastCancel.cs | 构建取消技能施放的服务器数据包 |
| SagaMap/Packets/Server/A - Shortcuts/SendDelShortcut.cs | 构建发送删除快捷方式的服务器数据包 |
| SagaMap/Packets/Server/A - Shortcuts/SendAddShortcut.cs | 构建发送添加快捷方式的服务器数据包 |
| SagaMap/Packets/Server/A - Shortcuts/SendShortcutList.cs | 构建发送快捷方式列表的服务器数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeItemOther.cs | 构建发送交易物品给对方的服务器数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeItem.cs | 构建发送交易物品的服务器数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeZeny.cs | 构建发送交易金币的服务器数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeOther.cs | 处理与交易相关的服务器通信 |
| SagaMap/Packets/Server/8 - Trade/TradeResult.cs | 处理交易结果的数据包 |
| SagaMap/Packets/Server/8 - Trade/Trade.cs | 处理交易操作的数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeZenyOther.cs | 处理交易货币的数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeCancel.cs | 处理交易取消的数据包 |
| SagaMap/Packets/Server/8 - Trade/TradeConfirm.cs | 处理交易确认的数据包 |
| SagaMap/Packets/Server/FF - Misc/Heartbeat.cs | 处理心跳请求的数据包 |
| SagaMap/Packets/Server/4 - Chat/SendWhisper.cs | 处理发送私聊消息的数据包 |
| SagaMap/Packets/Server/4 - Chat/SendChat.cs | 处理发送聊天消息的数据包 |
| SagaMap/Packets/Server/4 - Chat/SendSystemMessage.cs | 处理发送系统消息的数据包 |
| SagaMap/Packets/Server/7 - Quest/QuestRewardChoice.cs | 处理任务奖励选择的数据包 |
| SagaMap/Packets/Server/7 - Quest/RemoveQuest.cs | 处理移除任务的数据包 |
| SagaMap/Packets/Server/7 - Quest/SendQuestList.cs | 处理发送任务列表的数据包 |
| SagaMap/Packets/Server/7 - Quest/QuestInfo.cs | 处理任务信息的数据包 |
| SagaMap/Packets/Server/7 - Quest/RemoveNavPoint.cs | 处理移除导航点的数据包 |
| SagaMap/Packets/Server/7 - Quest/UpdateQuest.cs | 处理更新任务的数据包 |
| SagaMap/Packets/Server/7 - Quest/SendNavPoint.cs | 处理发送导航点信息的数据包 |
| SagaMap/Packets/Server/7  - Quest/QuestCompleted.cs | 处理任务完成的数据包 |
| SagaMap/Packets/Server/7  - Quest/QuestConfirm.cs | 处理确认任务的数据包 |
| SagaMap/Packets/Server/7  - Quest/QuestNote.cs | 处理任务注释的数据包 |
| SagaMap/Packets/Server/7  - Quest/QuestCancel.cs | 处理取消任务的数据包 |
| SagaMap/Packets/Server/7  - Quest/UpdateQuestSubStep.cs | 更新任务子步骤的数据包 |
| SagaMap/Packets/Server/7  - Quest/NPCNote.cs | 处理NPC注释的数据包 |
| SagaMap/Packets/Server/1,2 - Login/Identify.cs | 处理登录身份验证的数据包 |
| SagaMap/Packets/Server/1,2 - Login/AskCRC.cs | 请求CRC校验的数据包 |
| SagaMap/Packets/Server/1,2 - Login/SendAck.cs | 发送确认包的数据包 |
| SagaMap/Packets/Server/C - Mailbox/MailDeleteAnswer.cs | 处理邮件删除响应的数据包 |
| SagaMap/Packets/Server/C - Mailbox/MailArrived.cs | 处理邮件到达通知的数据包 |
| SagaMap/Packets/Server/C - Mailbox/GetMailItemAnswer.cs | 处理获取邮件物品的响应的数据包 |
| SagaMap/Packets/Server/C - Mailbox/SendMailData.cs | 发送邮件数据的数据包 |
| SagaMap/Packets/Server/C - Mailbox/MailSendAnswer.cs | 处理发送邮件响应的数据包 |
| SagaMap/Packets/Server/C - Mailbox/SendOutMailData.cs | 发送出站邮件数据的数据包 |
| SagaMap/Packets/Server/C - Mailbox/MailCancelAnswer.cs | 处理邮件取消响应的数据包 |
| SagaMap/Packets/Server/GetMailZenyAnswer.cs                         | 处理获取邮件金币回复的数据包                            |
| SagaMap/Packets/Server/MailOutbox.cs                                      | 处理发送邮件的数据包                                       |
| SagaMap/Packets/Server/MailList.cs                                            | 处理邮件列表的数据包                                         |
| SagaMap/Packets/Server/PartyMemberPosition.cs                         | 处理队伍成员位置的数据包                                   |
| SagaMap/Packets/Server/PartyNewMember.cs                             | 处理新加入队伍成员的数据包                               |
| SagaMap/Packets/Server/SendPartyInviteResult.cs                     | 处理发送组队邀请结果的数据包                           |
| SagaMap/Packets/Server/PartyMemberHPInfo.cs                        | 处理队伍成员血量信息的数据包                           |
| SagaMap/Packets/Server/PartyMemberInfo.cs                            | 处理队伍成员信息的数据包                                 |
| SagaMap/Packets/Server/PartyMemberQuit.cs                            | 处理队伍成员退出的数据包                                 |
| SagaMap/Packets/Server/SendPartyInfo.cs                                | 处理发送组队信息的数据包                                 |
| SagaMap/Packets/Server/SendPartyInvite.cs                            | 处理发送组队邀请的数据包                                 |
| SagaMap/Packets/Server/PartyDismissed.cs                             | 处理队伍解散的数据包                                     |
| SagaMap/Packets/Server/PartyMemberLoot.cs                           | 处理队伍成员拾取物品的数据包                           |
| SagaMap/Packets/Server/PartyMemberSPInfo.cs                      | 处理队伍成员特殊能力(SP)信息的数据包             |
| SagaMap/Packets/Server/MarketStart.cs                                     | 处理市场交易开始的数据包                                 |
| SagaMap/Packets/Server/MarketSearchResult.cs                         | 处理市场搜索结果的数据包                                 |
| SagaMap.Packets.Server.11 - Market.MarketDeleteItem.cs    | 处理市场删除物品的数据包                                     |
| SagaMap.Packets.Server.11 - Market.MarketMessageResult.cs | 处理市场消息结果的数据包                                     |
| SagaMap.Packets.Server.11 - Market.MarketBuyItem.cs       | 处理市场购买物品的数据包                                     |
| SagaMap.Packets.Server.11 - Market.MarketRegister.cs      | 处理市场注册的数据包                                         |
| SagaMap.Packets.Server.11 - Market.MarketMessage.cs       | 处理市场消息的数据包                                         |
| SagaMap.Packets.Server.11 - Market.MarketOwnItemResult.cs | 处理市场拥有物品结果的数据包                                 |
| SagaMap.Packets.Server.11 - Market.MarketComment.cs       | 处理市场评论的数据包                                         |
| SagaMap.Packets.Server.10 - Scenario.ScenarioStepComplete.cs | 处理剧情步骤完成的数据包                                   |
| SagaMap.Packets.Server.10 - Scenario.ScenarioEventEnd.cs   | 处理剧情事件结束的数据包                                   |
| SagaMap.Packets.Server.10 - Scenario.InitScenario.cs     | 处理初始化剧情的数据包                                       |
| SagaMap.Packets.Server.10 - Scenario.ScenarioEvent.cs    | 处理剧情事件的数据包                                         |
| SagaMap.Packets.Server.3 - Map.JobLevels.cs              | 处理职业等级的数据包                                         |
| SagaMap.Packets.Server.3 - Map.SendIdent.cs              | 发送地图服务器身份信息的数据包                               |
| SagaMap.Packets.Server.3 - Map.ActorTeleport.cs          | 处理角色传送的数据包                                         |
| SagaMap.Packets.Server.3 - Map.ActorPlayerInfo.cs        | 处理角色信息的数据包                                         |
| SagaMap.Packets.Server.3 - Map.SendTime.cs               | 发送游戏时间和背景音乐的数据包                               |
| SagaMap/Packets/Server/LevelUp.cs                          | 处理服务器端发送角色升级的数据包      |
| SagaMap/Packets/Server/CharStatus.cs                       | 处理游戏角色的状态信息               |
| SagaMap/Packets/Server/UpdateActorYaw.cs                   | 处理角色方向角更新的数据包            |
| SagaMap/Packets/Server/WideMoveStart.cs                    | 创建角色宽范围移动开始的数据包           |
| SagaMap/Packets/Server/ActorMoveStart.cs                   | 发送角色移动开始消息的数据包            |
| SagaMap/Packets/Server/CharExtStatus.cs                    | 设置角色的属性和状态相关信息            |
| SagaMap/Packets/Server/ActorPCInfo.cs                      | 构建表示角色信息的数据包               |
| SagaMap/Packets/Server/OtherActorTeleport.cs               | 创建与其他角色传送相关的数据包           |
| SagaMap/Packets/Server/ActorDelete.cs                      | 创建角色删除的数据包                  |
| SagaMap/Packets/Server/ActorSelection.cs                   | 发送选定角色的生命值和技能点值的数据包       |
| SagaMap/Packets/Server/ActorSetEquip.cs                    | 设置角色的装备信息                   |
| SagaMap/Packets/Server/Dive.cs                             | 发送选中角色的生命值和技能点值的数据包       |
| SagaMap/Packets/Server/TakeDamage.cs                       | 处理选定角色的生命值和技能点值的数据包       |
| SagaMap/Packets/Server/BattleStats.cs                      | 构建表示战斗属性的数据包               |
| SagaMap/Packets/Server/SendStart.cs                        | 发送启动信息的数据包                  |
| SagaMap/Packets/Server/ChangedJob.cs                       | 处理角色职业变更相关的数据包             |
| SagaMap/Packets/Server/ActorMoveStop.cs | 创建并设置用于停止角色移动的网络数据包 |
| SagaMap/Packets/Server/ActorNPCMoveStart.cs | 创建一个用于服务器端的ActorNPCMoveStart数据包 |
| SagaMap/Packets/Server/ActorChangeState.cs| 创建并设置用于改变角色状态的网络数据包 |
| SagaMap/Packets/Server/ChangeJobCosts.cs | 创建并设置改变职业花费的网络数据包 |
| SagaMap/Packets/Server/ShowMapInfo.cs | 创建并设置用于显示地图信息的网络数据包 |
| SagaMap/Packets/Server/P0315.cs | 创建一个P0315数据包 |
| SagaMap/Packets/Server/ReturnMapList.cs | 创建并设置用于返回地图列表的网络数据包 |
| SagaMap/Packets/Server/ChangeJob.cs | 创建一个用于职业改变的网络数据包 |
| SagaMap/Packets/Server/RegisterBlacklistChar.cs | 创建一个用于将角色添加到黑名单的数据包 |
| SagaMap/Packets/Server/RefreshBlacklist.cs | 创建一个用于刷新黑名单的数据包 |
| SagaMap/Packets/Server/UnregisterFriendlistChar.cs | 创建一个用于将角色从好友列表中删除的数据包 |
| SagaMap/Packets/Server/RegisterFriendlistChar.cs | 创建一个用于将角色添加到好友列表的数据包 |
| SagaMap/Packets/Server/RefreshFriendlist.cs | 创建一个用于刷新好友列表的数据包 |
| SagaMap/Packets/Server/UnregisterBlacklistChar.cs | 创建一个用于将角色从黑名单中删除的数据包 |
| SagaMap/Packets/Server/SendSupplyList.cs | 创建并设置用于发送补给清单的网络数据包 |
| SagaMap/Packets/Server/SendSupplyResult.cs | 创建一个用于发送补给结果的网络数据包 |
| SagaMap/Packets/Server/6 - NPC and Battle/SendHateInfo.cs | 发送角色仇恨信息的数据包                                       |
| SagaMap/Packets/Server/6 - NPC and Battle/NPCLeave.cs | 处理NPC离开时的数据包                                         |
| SagaMap/Packets/Server/6 - NPC and Battle/SendNpcInventory.cs | 发送NPC物品清单的数据包                                       |
| SagaMap/Packets/Server/6 - NPC and Battle/SendSupplyMenu.cs | 发送供应菜单数据的数据包                                       |
| SagaMap/Packets/Server/6 - NPC and Battle/NPCMenu.cs | 处理NPC菜单的数据包                                           |
| SagaMap/Packets/Server/6 - NPC and Battle/ActorUpdateIcon.cs | 更新角色图标的数据包                                           |
| SagaMap/Packets/Server/6 - NPC and Battle/ActorNPCInfo.cs | 发送角色或NPC信息的数据包                                     |
| SagaMap/Packets/Server/6 - NPC and Battle/NPCChat.cs | 处理与NPC对话相关的数据包                                     |
| SagaMap/Packets/Server/6 - NPC and Battle/ActorItemInfo.cs | 发送角色或NPC物品信息的数据包                                 |
| SagaMap/Packets/Server/6 - NPC and Battle/SendWarpList.cs | 发送传送列表的数据包                                         |
| SagaMap/Packets/Server/6 - NPC and Battle/NPCSpeech.cs | 处理NPC Speech相关的数据包                                    |
| SagaMap/Packets/Server/6 - NPC and Battle/ActorAnimation.cs | 处理角色动画相关的数据包                                     |
| SagaMap/Packets/Server/5 - Items/MoveReply.cs | 处理服务器回复的移动操作数据包                                 |
| SagaMap/Packets/Server/5 - Items/SendZeny.cs | 发送金币数据的数据包                                         |
| SagaMap/Packets/Server/5 - Items/WeaponStone.cs | 处理武器石数据包                                               |
| SagaMap/Packets/Server/5 - Items/AddItem.cs | 添加物品数据的数据包                                           |
| SagaMap/Packets/Server/5 - Items/ExchangeAddition.cs | 创建服务器端的交换补充数据包                                                                                      |
| SagaMap/Packets/Server/5 - Items/NpcShopList.cs | 创建NPC商店物品列表的封包                                                                       |
| SagaMap/Packets/Server/5 - Items/DeleteItem.cs | 处理删除物品的操作                                                                                    |
| SagaMap/Packets/Server/5 - Items/WeaponMove.cs | 创建表示武器移动的信息的封包                                                                  |
| SagaMap/Packets/Server/5 - Items/NPCDropListResult.cs | 发送NPC掉落物品列表的封包                                                                        |
| SagaMap/Packets/Server/5 - Items/WeaponAdjust.cs | 创建用于调整武器属性的封包                                                                       |
| SagaMap/Packets/Server/5 - Items/ItemAdjust.cs | 创建用于调整物品属性的封包                                                                         |
| SagaMap/Packets/Server/5 - Items/UseDyeingItem.cs | 创建用于染色物品的封包                                                                             |
| SagaMap/Packets/Server/5 - Items/MoveItem.cs | 创建物品移动的封包                                                                                   |
| SagaMap/Packets/Server/5 - Items/WeaponTypeChange.cs | 创建表示武器类型更改的封包                                                                    |
| SagaMap/Packets/Server/5 - Items/ListInventory.cs | 创建表示物品清单的封包                                                                              |
| SagaMap/Packets/Server/5 - Items/ShowMap.cs | 发送地图信息的封包                                                                                     |
| SagaMap/Packets/Server/5 - Items/WeaponSwitch.cs | 创建表示武器切换的封包                                                                            |
| SagaMap/Packets/Server/5 - Items/SetInventorySlotCount.cs | 设置物品槽位数量的封包                                                                           |
| SagaMap/Packets/Server/5 - Items/UpdateItem.cs | 更新物品信息的封包                                                                                   |
| SagaMap/Packets/Server/5 - Items/WeaponList.cs | 创建表示武器列表的封包                                                                                 |
| --- | --- |
| SagaMap/Packets/Server/ListEquipment.cs | 构建发送角色装备列表的数据包 |
| SagaMap/Packets/Server/DeleteExchangeAddition.cs | 构建发送删除物品交换附加信息的数据包 |
| SagaMap/Packets/Server/ListWarehouse.cs | 构建发送仓库物品列表的数据包 |
| --- | --- |
| SagaMap/Packets/Login/Get/SendGUID.cs | 构建发送GUID的数据包 |
| SagaMap/Packets/Login/Get/MapPing.cs | 构建发送地图Ping的数据包 |
| SagaMap/Packets/Login/Get/SendKey.cs | 构建发送密钥的数据包 |
| SagaMap/Packets/Login/Get/IdentAnswer.cs | 构建发送身份识别响应的数据包 |
| SagaMap/Packets/Login/Send/Identify.cs | 构建发送身份识别信息的数据包 |
| SagaMap/Packets/Login/Send/MapPong.cs | 构建发送地图Pong的数据包 |
| --- | --- |
| SagaMap/Party/Party.cs | 定义处理Party相关操作的类 |
| SagaMap/Party/PartyManager.cs | 管理Party对象的类 |
| --- | --- |
| SagaMap/Scripting/MapItem.cs | 处理地图物品相关操作的类 |
| SagaMap/Scripting/Script.cs | 处理脚本相关操作的类 |
| SagaMap/Scripting/Mob.cs | 处理移动物体相关操作的类 |
| SagaMap/Scripting/QuestGroup.cs | 处理任务组相关操作的类 |
| SagaMap/Scripting/Scenario.cs | 处理场景相关操作的类 |
| SagaMap/Scripting/Ship.cs               | 处理和管理Saga游戏地图服务器客户端的船只相关操作                    |
| SagaMap/Scripting/QuestElement.cs      | 处理和管理任务元素，包括任务步骤处理和任务的进展等操作               |
| SagaMap/Scripting/Npc.cs                | 处理和管理NPC角色的相关操作，包括对话、任务和商店等功能                 |
| SagaMap/Scripting/Mailbox.cs            | 处理和管理邮箱的相关操作，包括发送和接收邮件等功能                     |
| SagaMap/Scripting/Shop.cs               | 处理和管理商店的相关操作，包括物品购买和出售等功能                      |
| --- | --- |
| SagaMap/Network/Client/MapClient.Skill.cs    | 处理客户端的技能相关操作，包括施放技能和使用物品技能等                  |
| SagaMap/Network/Client/MapClient.Items.cs    | 处理客户端的物品相关操作，包括移动、装备和出售物品等                      |
| SagaMap/Network/Client/MapClient.Shortcuts.cs | 处理客户端的快捷方式相关操作，包括添加和删除快捷方式等                    |
| SagaMap/Network/Client/MapClient.Map.cs      | 处理客户端的地图相关操作，包括加载地图和切换地图等功能                    |
| SagaMap/Network/Client/MapClient.Mail.cs     | 处理客户端的邮件相关操作，包括发送和接收邮件等功能                      |
| SagaMap/Network/Client/MapClient.Quest.cs    | 处理客户端的任务相关操作，包括任务进度和任务奖励等功能                    |
| SagaMap/Network/Client/MapClient.NPC.cs      | 处理客户端的NPC相关操作，包括NPC对话和交互等功能                        |
| SagaMap/Network/Client/MapClient.Login.cs    | 处理客户端的登录和认证相关操作，包括用户登录和登出等功能                  |
| SagaMap/Network/Client/MapClient.Friendlist.cs | 处理客户端的好友列表相关操作，包括添加和删除好友等功能                    |
| SagaMap/Network/Client/MapClient.cs        | 管理客户端与服务器之间的通信和状态，包括发送和接收消息等功能               |
| SagaMap/Network/Client/MapClient.Party.cs   | 处理客户端的组队相关操作，包括队伍邀请和队伍管理等功能                     |
| SagaMap/Network/Client/MapClient.Trade.cs | 处理角色交易相关功能                                         |
| SagaMap/Network/Client/MapClient.Chat.cs  | 处理角色聊天功能                                             |
| SagaMap/Network/Client/MapClient.Market.cs  | 处理角色市场相关功能                                          |
| --- | --- |
| SagaMap/Network/LoginServer/LoginSession.cs | 处理登录服务器会话连接与认证功能                                   |
| SagaMap/Bonus/BonusHandler.cs            | 处理奖励系统相关功能                                            |
| SagaMap/Bonus/AdditionHandler.cs         | 处理奖励系统附属功能                                            |
| --- | --- |
| SagaMap/Skills/SkillInit.cs              | 初始化技能系统                                               |
| SagaMap/Skills/SkillIDs.cs               | 定义技能ID枚举                                              |
| SagaMap/Skills/SkillAttack.cs            | 处理技能攻击功能                                              |
| SagaMap/Skills/CalcHit.cs                | 计算命中率与伤害功能                                             |
| SagaMap/Skills/SkillFactory.cs           | 技能工厂，管理与处理技能相关的操作                                 |
| SagaMap/Skills/CalcFlee.cs               | 计算逃跑相关值                                               |
| SagaMap/Skills/CalcHPSP.cs               | 计算角色的HP和SP                                              |
| SagaMap/Skills/CalcDef.cs                | 计算角色防御力与魔法防御力                                         |
| SagaMap/Skills/SkillHandler.cs           | 技能处理器，处理技能相关的操作                                     |
| SagaMap/Skills/CalcAtk.cs                | 计算角色物理攻击力与魔法攻击力的功能                                   |
| --- | --- |
| SagaMap/Skills/Additions/Global/DefaultBuff.cs | 处理全局技能附加效果：默认增益        |
| SagaMap/Skills/Additions/Global/DefaultStance.cs | 处理全局技能附加效果：默认姿态        |
| SagaMap/Skills/Additions/Global/DefaultPassiveSkill.cs | 处理全局技能附加效果：默认被动技能    |
| --- | --- |
| SagaMap/Skills/Additions/Novice/ShortSwordMastery.cs | 处理初心者技能：短剑精通               |
| SagaMap/Skills/Additions/Novice/Integritas.cs | 处理初心者技能：坚韧                   |
| --士兵- | --- |
| SagaMap/Skills/Additions/Recruit/CloseOrderDrill.cs | 处理士兵技能：紧凑阵型训练           |
| SagaMap/Skills/Additions/Recruit/Designation.cs | 处理士兵技能：指定目标               |
| SagaMap/Skills/Additions/Recruit/DampRifleMastery.cs | 处理士兵技能：防水步枪精通           |
| --- | --- |
| SagaMap/Skills/Additions/Thief/RapidRun.cs | 处理盗贼技能：快速奔跑               |
| --- | --- |
| SagaMap/Skills/SkillTypes/12/OpenBox.cs | 处理和管理打开宝箱的操作 |
| --- | --- |
| SagaMap/Skills/SkillTypes/Global/NormalAttack.cs | 处理和管理普通攻击技能                                     |
| SagaMap/Skills/SkillTypes/Global/PromiseStone.cs | 处理和管理"PromiseStone"技能                               |
| --初心者- | --- |
| SagaMap/Skills/SkillTypes/Novice/AppealSympathy.cs | 处理初心者技能类型：吸引同情力         |
| SagaMap/Skills/SkillTypes/Novice/InsightStrike.cs | 处理初心者技能类型：洞察打击           |
| SagaMap/Skills/SkillTypes/Novice/ImprovedCombo.cs | 处理初心者技能类型：强化连击           |
| SagaMap/Skills/SkillTypes/Novice/PowerStrike.cs | 处理初心者技能类型：强力一击           |
| SagaMap/Skills/SkillTypes/Novice/ChakraaBreath.cs | 处理初心者技能类型：气场吐息           |
| SagaMap/Skills/SkillTypes/Novice/ActDead.cs | 处理初心者技能类型：假装死亡           |
| SagaMap/Skills/SkillTypes/Novice/QuickBlow.cs | 处理初心者技能类型：快速打击           |
| SagaMap/Skills/SkillTypes/Novice/MartialArts.cs | 处理和管理初心者角色的武术技能 |
| SagaMap/Skills/SkillTypes/Novice/ShortSwordMastery.cs | 处理和管理初心者角色的短剑技能 |
| SagaMap/Skills/SkillTypes/Novice/Integritas.cs | 处理和管理初心者角色的诚信技能 |
| SagaMap/Skills/SkillTypes/Novice/WhiteShortSwordMastery.cs | 处理和管理初心者角色的白色短剑技能 |
| SagaMap/Skills/SkillTypes/Novice/Tension.cs | 处理和管理初心者角色的紧张技能 |
| --士兵- | --- |
| SagaMap/Skills/SkillTypes/Recruit/PiercingShot.cs | 处理和管理招募角色的穿刺射击技能 |
| SagaMap/Skills/SkillTypes/Recruit/StrongMind.cs | 处理和管理招募角色的坚强心智技能 |
| SagaMap/Skills/SkillTypes/Recruit/PredatorFocus.cs | 处理和管理招募角色的猎杀专注技能 |
| SagaMap/Skills/SkillTypes/Recruit/CloseOrderDrill.cs | 处理和管理招募角色的集结演练技能 |
| SagaMap/Skills/SkillTypes/Recruit/Tracking.cs | 处理和管理招募角色的追踪技能 |
| SagaMap/Skills/SkillTypes/Recruit/Designation.cs | 处理和管理招募角色的指派技能 |
| SagaMap/Skills/SkillTypes/Recruit/BayonetStance.cs | 处理和管理招募角色的刺刀姿态技能 |
| SagaMap/Skills/SkillTypes/Recruit/FreezingShot.cs | 处理和管理招募角色的冰冻射击技能 |
| SagaMap/Skills/SkillTypes/Recruit/Disarm.cs | 处理和管理招募角色的解除武装技能 |
| SagaMap/Skills/SkillTypes/Recruit/LuringShot.cs | 处理和管理招募角色的诱导射击技能 |
| SagaMap/Skills/SkillTypes/Recruit/RotatingFireShot.cs                               | 处理旋转射击技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Recruit/FocusShot.cs                                      | 处理专注射击技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Recruit/DampRifleMastery.cs                               | 处理阻尼步枪精通技能的效果                                                                              |
| SagaMap/Skills/SkillTypes/Recruit/FinalBlow.cs                                      | 处理致命一击技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Recruit/FirePractice.cs                                   | 处理火焰实践技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Recruit/PolleoShot.cs                                     | 处理波力射击技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Recruit/AimingShot.cs                                     | 处理瞄准射击技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Recruit/FlinteSlam.cs                                     | 处理打击技能的效果                                                                                    |
| --盗贼- | --- |
| SagaMap/Skills/SkillTypes/Thief/RapidRun.cs                                       | 处理快速奔跑技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Thief/SharpenedBlades.cs                                | 处理磨刀技能的效果                                                                                    |
| SagaMap/Skills/SkillTypes/Thief/FatalContract.cs                                  | 处理致命契约技能的效果                                                                                  |
| SagaMap/Skills/SkillTypes/Thief/StripArmor.cs                                     | 处理剥离护甲技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Thief/ArmorSmash.cs                                     | 处理护甲打击技能的效果                                                                                 |
| SagaMap/Skills/SkillTypes/Thief/Disguise.cs                                       | 处理伪装技能的效果                                                                                    |
| SagaMap/Skills/SkillTypes/Thief/VenomCoat.cs                                      | 处理毒液护甲技能的效果                                                                                  |
| SagaMap/Skills/SkillTypes/Thief/ManhoodBreaker.cs                                 | 处理破男技能的效果                                                                                    |
| SagaMap/Skills/SkillTypes/Thief/ShadowStep.cs             | 处理和管理盗贼职业的技能类型，实现影步技能                     |
| --剑士- | --- |
| SagaMap/Skills/SkillTypes/Swordman/ShieldCharge.cs          | 处理和管理剑士职业的技能类型，实现盾冲技能                     |
| SagaMap/Skills/SkillTypes/Swordman/Provoke.cs                | 处理和管理剑士职业的技能类型，实现嘲讽技能                     |
| SagaMap/Skills/SkillTypes/Swordman/MagnumBreak.cs           | 处理和管理剑士职业的技能类型，实现破碎技能                     |
| SagaMap/Skills/SkillTypes/Swordman/CourageousAssault.cs    | 处理和管理剑士职业的技能类型，实现勇敢的突袭技能               |
| SagaMap/Skills/SkillTypes/Swordman/ArtOfWarrior.cs         | 处理和管理剑士职业的技能类型，实现战士之道技能                 |
| SagaMap/Skills/SkillTypes/Swordman/ShieldBlock.cs          | 处理和管理剑士职业的技能类型，实现盾牌格挡技能                 |
| SagaMap/Skills/SkillTypes/Swordman/DefensiveStance.cs       | 处理和管理剑士职业的技能类型，实现防守姿态技能                 |
| SagaMap/Skills/SkillTypes/Swordman/ChargeAttack.cs         | 处理和管理剑士职业的技能类型，实现冲锋攻击技能                 |
| SagaMap/Skills/SkillTypes/Swordman/MockingBlow.cs         | 处理和管理剑士职业的技能类型，实现嘲讽击技能                   |
| SagaMap/Skills/SkillTypes/Swordman/Poking.cs               | 处理和管理剑士职业的技能类型，实现刺杀技能                     |
| SagaMap/Skills/SkillTypes/Swordman/LongSwordMastery.cs    | 处理和管理剑士职业的技能类型，实现长剑掌握技能                 |
| SagaMap/Skills/SkillTypes/Swordman/InternalInjury.cs      | 处理和管理剑士职业的技能类型，实现内伤技能                     |
| SagaMap/Skills/SkillTypes/Swordman/DefenceMastery.cs      | 处理和管理剑士职业的技能类型，实现防御掌握技能                 |
| SagaMap/Skills/SkillTypes/Swordman/StrengthenRecovery.cs  | 处理和管理剑士职业的技能类型，实现强化恢复技能                 |
| SagaMap/Skills/SkillTypes/Swordman/QuickenAttack.cs       | 处理和管理剑士职业的技能类型，实现加速攻击技能                 |
| --魔法师- | --- |
| SagaMap/Skills/SkillTypes/Enchanter/SinisterStrike.cs | 处理和管理"SinisterStrike"技能                             |
| SagaMap/Skills/SkillTypes/Enchanter/MentalTraining.cs | 处理和管理"精神训练"技能                                   |
| SagaMap/Skills/SkillTypes/Enchanter/Prospect.cs | 处理和管理"Prospect"技能                                   |
| SagaMap/Skills/SkillTypes/Enchanter/FireBall.cs | 处理和管理"FireBall"技能                                   |
| SagaMap/Skills/SkillTypes/Enchanter/Meditation.cs | 处理和管理"冥想"技能                                       |
| SagaMap/Skills/SkillTypes/Enchanter/Heal.cs | 处理和管理治疗技能                                         |
| SagaMap/Skills/SkillTypes/Enchanter/ThornShackler.cs | 处理和管理"ThornShackler"技能                              |
| SagaMap/Skills/SkillTypes/Enchanter/Training.cs | 处理和管理训练技能                                         |
| SagaMap/Skills/SkillTypes/Enchanter/IceResistance.cs | 处理和管理冰抗性技能                                       |
| SagaMap/Skills/SkillTypes/Enchanter/Memorize.cs | 处理和管理"Memorize"技能                                  |
| SagaMap/Skills/SkillTypes/Enchanter/SoulResistance.cs | 处理和管理灵魂抗性技能                                     |
| SagaMap/Skills/SkillTypes/Enchanter/SkadiRabies.cs | 处理和管理"SkadiRabies"技能                               |
| SagaMap/Skills/SkillTypes/Enchanter/LightningResistance.cs | 处理和管理闪电抗性技能                                     |
| SagaMap/Skills/SkillTypes/Enchanter/WeaponBlessing.cs | 处理和管理武器祝福技能                                     |
| SagaMap/Skills/SkillTypes/Enchanter/ArmorBlessing.cs       | 处理和管理ArmorBlessing技能                   |
| SagaMap/Skills/SkillTypes/Enchanter/SummonLightning.cs     | 处理和管理SummonLightning技能                 |
| SagaMap/Skills/SkillTypes/Enchanter/SwordStickMastery.cs   | 处理和管理SwordStickMastery技能               |
| SagaMap/Skills/SkillTypes/Enchanter/FireResistance.cs      | 处理和管理FireResistance技能                  |
| SagaMap/Skills/SkillTypes/Enchanter/IceBolt.cs             | 处理和管理IceBolt技能                         |
| SagaMap/Skills/SkillTypes/Enchanter/MentalPower.cs         | 处理和管理MentalPower技能                     |
| SagaMap/Skills/SkillTypes/Enchanter/Nutrition.cs           | 处理和管理Nutrition技能                       |
| SagaMap/Skills/SkillTypes/Enchanter/FireBolt.cs            | 处理和管理FireBolt技能                        |
| SagaMap/Skills/SkillTypes/Enchanter/SwordstickStance.cs    | 处理和管理SwordstickStance技能                |
| --- | --- |
| SagaMap/Properties/AssemblyInfo.cs                         | 定义程序集的属性信息                          |
| SagaMap/ActorEventHandlers/Item_EventHandler.cs           | 处理和管理物品事件                            |
| SagaMap/ActorEventHandlers/PC_EventHandler.cs             | 处理和管理玩家角色事件                        |
| SagaMap/ActorEventHandlers/NPC_EventHandler.cs            | 处理和管理NPC角色事件                         |
| SagaMap/Quest/QuestsManager.cs                            | 管理游戏中的任务                              |
| SagaMap/PC/PC.cs                                         | 处理和管理玩家角色相关的逻辑                  |








### xml


| 文件名                                                   | 功能                                                         |
| --- | --- |
| Saga_Legacy_Source/ConfigFiles/MapConfig.xml       | 存储地图配置信息的XML文件                             |
| Saga_Legacy_Source/ConfigFiles/CharConfig.xml       | 存储角色配置信息的XML文件                            |
| Saga_Legacy_Source/SagaLogin/bin/Debug/Db4objects.Db4o.xml | Db4o数据库配置文件                                      |
| Saga_Legacy_Source/SagaLogin/bin/Debug/SagaDB.xml  | SagaDB程序集文档注释                                |
| Saga_Legacy_Source/SagaLogin/bin/Debug/SagaLib.xml   | 程序集中Packet类的描述文档                            |
| Saga_Legacy_Source/SagaLogin/bin/x86/Release/Db4objects.Db4o.xml | Db4o数据库配置文件（Release版本）               |
| Saga_Legacy_Source/DB/portalDB.xml                               | 存储门户信息的XML文件                                  |
| Saga_Legacy_Source/DB/itemDB.xml                                    | 存储物品信息的XML文件                                   |
| Saga_Legacy_Source/DB/skillDB.xml                                   | 存储技能信息的XML文件                                   |
| Saga_Legacy_Source/DB/weaponInfo.xml                             | 存储武器信息的XML文件                                  |
| Saga_Legacy_Source/DB/MapInfo.xml                                | 存储地图信息的XML配置文件                             |
| Saga_Legacy_Source/DB/MobDB.xml                                  | 存储怪物属性的XML文件                                   |
| Saga_Legacy_Source/DB/exp.xml                                        | 存储角色经验值的XML文件                                |
| Saga_Legacy_Source/DB/additionDB.xml                                | 存储附加属性信息的XML文件                             |
| Saga_Legacy_Source/DB/spawntemplates.xml                       | 存储生成点模板信息的XML文件                           |
| Saga_Legacy_Source/DB/spawns/cog_f03.xml                    | 特定地图中敌人生成点的XML文件                      |
| DB/spawns/Hod_f00.xml                            | 定义Hod地图上角色的生成点和属性                           |
| DB/spawns/echo_d01.xml                           | 定义特定区域生成对象的位置和属性                           |
| DB/spawns/echo_f01.xml                           | 定义特定区域生成对象的位置和属性                           |
| DB/spawns/Hod_f02.xml                            | 定义Hod地图2上怪物的生成点和属性                         |
| DB/spawns/Prt_f01.xml                            | 定义Prt地图1上生成的角色和对象位置和属性                 |
| DB/spawns/Hod_d02.xml                            | 定义Hod地图2上生成的怪物的位置和属性                     |
| DB/spawns/Prt_f03.xml                            | 定义Prt地图3上生成的怪物的位置和属性                     |
| DB/spawns/Alf_f02.xml                            | 定义Alf地图2上生成的怪物的位置和属性                     |
| DB/spawns/cog_d01.xml                            | 定义在cog地图上怪物的生成点和属性                         |
| DB/spawns/Hod_d01.xml                            | 定义Hod地图上怪物的生成点和属性                           |
| DB/spawns/Prt_d01.xml                            | 定义Prt地图上怪物的生成点和属性                           |
| DB/spawns/rag2startzone_01.xml                   | 定义在startzone地图上怪物的生成点和属性                   |
| DB/spawns/Alf_d01.xml                            | 定义Alf地图上生成的怪物的位置和属性                       |
| DB/spawns/Prt_f04.xml                            | 定义Prt地图4上生成的怪物的位置和属性                       |
| DB/spawns/Alf_f03.xml                            | 定义Alf地图3上生成的怪物的位置和属性                       |
| DB/spawns/Prt_f02.xml                            | 定义Prt地图2上生成的怪物的位置和属性                       |
| DB/spawns/Hod_d03.xml | 定义Hod_d03地图中敌人的生成点、位置和属性 |
| DB/spawns/cog_f02.xml | 定义cog_f02地图中角色的生成点、位置和属性 |
| Diagrams/bin/Release/Db4objects.Db4o.xml | Db4objects.Db4o程序集的文档注释 |
| Diagrams/bin/Release/SagaLogin.xml | SagaLogin项目的代码成员和注释 |
| Diagrams/bin/Release/SagaDB.xml | SagaDB项目中关于数据库操作的成员和注释 |
| Diagrams/bin/Release/SagaLib.xml | SagaLib程序集中一些类、方法和属性的描述和注释 |
| Diagrams/bin/Debug/Db4objects.Db4o.xml | Db4objects.Db4o程序集的文档注释 |
| Diagrams/bin/Debug/SagaLogin.xml | SagaLogin项目的代码成员和注释 |
| Diagrams/bin/Debug/SagaDB.xml | SagaDB项目中关于数据库操作的成员和注释 |
| Diagrams/bin/Debug/SagaLib.xml | SagaLib程序集中一些类、方法和属性的描述和注释 |
| Diagrams/bin/x86/Release/Db4objects.Db4o.xml | Db4objects.Db4o程序集的文档注释 |
| DB4OServer/Db4objects.Db4o.Tools.xml | Db4objects.Db4o.Tools程序集的文档 |
| DB4OServer/Db4objects.Db4o.xml | Db4objects.Db4o程序集的文档 |
| SagaGateWay/bin/Release/SagaLib.xml | SagaGateWay程序集中一些类、方法和属性的描述和注释 |
| SagaGateWay/bin/Debug/SagaLib.xml | SagaGateWay程序集中一些类、方法和属性的描述和注释 |
| SagaDB/Db4objects.Db4o.Tools.xml | Db4objects.Db4o.Tools程序集的文档 |
| SagaDB/Db4objects.Db4o.xml | 定义Saga Legacy游戏中各地图上角色、怪物和对象的生成点、位置和属性的数据库映射文件。 |
| SagaDB/bin/Debug/Db4objects.Db4o.xml | 同上，但位于Debug目录中。 |
| SagaDB/bin/Debug/SagaLib.xml | 描述SagaLib命名空间下的类和方法的XML文档。 |
| SagaDB/bin/x86/Release/Db4objects.Db4o.xml | 同上，但位于Release目录中。 |
| SQL Files/MySQL/Update-sagamap-294.sql | 在MySQL数据库的"char"表中更新列定义，包括属性和默认值修改。 |
| SQL Files/MySQL/Update-sagamap-425.sql | 创建或更新MySQL数据库中的"quest"表，添加或修改列定义。 |
| SQL Files/MySQL/sagalogin.sql | 创建MySQL数据库中的"login"表，用于用户登录认证。 |
| SQL Files/MySQL/Update-sagamap-548.sql | 创建或更新MySQL数据库中的"storage"表，包括增加或修改列定义。 |
| SQL Files/MySQL/Update-sagamap-527.sql | 修改MySQL数据库中"inventory"表的列定义。 |
| SQL Files/MySQL/Update-sagamap-427.sql | 向MySQL数据库的"quest"表添加新的列，并定义其数据类型和约束条件。 |
| SQL Files/MySQL/Update-sagamap-438.sql | 修改MySQL数据库中的表定义，包括"skills"表和"char"表。 |
| SQL Files/MySQL/Update-sagalogin-513.sql | 修改MySQL数据库中的"login"表，添加一个新的列。 |
| SQL Files/MySQL/Update-sagamap-536.sql | 修改MySQL数据库中的表定义，包括"char"表和"MapInfo"表。 |
| SQL Files/MySQL/Update-sagamap-388..sql | 修改MySQL数据库中的"char"表，添加新的列。 |
| SQL Files/MySQL/Update-sagalogin-616.sql | 定义MySQL数据库中的存储过程和修改"login"表的索引。 |
| SQL Files/MySQL/Update-sagamap-467.sql | 更新MySQL数据库的"joblevel"表，添加新的列。 |
| SQL Files/MySQL/sagamap.sql                           | 创建Saga Legacy游戏的数据库，并定义其结构。                           |
| SQL Files/MySQL/Update-sagamap-699.sql                | 在database表中添加新的列。                      |
| SQL Files/MySQL/Update-sagamap-317.sql                | 在shortcuts表中添加新的列以扩展功能。                                |
| SQL Files/MySQL/Update-sagamap-612.sql           | 更新market表的结构，添加新的列。              |
| SQL Files/MySQL/Update-sagamap-585.sql                | 更新mail表的结构，添加新的列。                       |
| SQL Files/MySQL/Update-sagamap-513.sql           | 在char表中添加新的列来扩展功能。                   |
| SQL Files/MySQL/Update-sagamap-473.sql                | 在weapon表中添加新的列以增强功能。                     |
| SQL Files/MySQL/Update-sagamap-332.sql           | 在skills表中添加新的列以增加功能。                       |
| SQL Files/MySQL/Update-sagamap-296.sql                | 更新weapon表的结构以满足项目需求。                    |
| SQL Files/MySQL/Update-sagamap-616.sql           | 在market表、char表和inventory表上添加索引以改进检索性能。 |
| SQL Files/MySQL/Update-sagamap-521.sql           | 在quest表中添加新的列以增强功能。                    |
| SQL Files/MSSQL/saga.sql                              | 创建和删除Saga Legacy游戏中的数据库表。               |
| DB Editor/DB Editor_vs2008.csproj        | 用于创建和管理数据库的编辑器项目。                         |
| DB Editor/DB Editor.csproj                      | 用于创建和管理数据库的编辑器项目。                          |
| SagaLogin/SagaLogin.csproj                 | 用于管理Saga Legacy游戏中的登录功能的项目。           |
| SagaLogin/SagaLogin_vs2008.csproj     | 用于管理Saga Legacy游戏中的登录功能的项目。           |
| Diagrams/Diagrams_vs2008.csproj                                   | Saga游戏中的图表功能项目配置文件                               |
| Diagrams/Diagrams.csproj                                          | Saga游戏中的图表功能项目配置文件                               |
| DB4OServer/DB4OServer_vs2008.csproj                                 | Saga游戏中的DB4OServer应用程序配置文件                         |
| DB4OServer/DB4OServer.csproj                                        | Saga游戏中的DB4OServer应用程序配置文件                         |
| SagaGateWay/SagaGateWay_vs2008.csproj                                | Saga游戏中的网关应用程序配置文件                               |
| SagaGateWay/SagaGateWay.csproj                                       | Saga游戏中的网关应用程序配置文件                               |
| SagaDB/SagaDB_vs2008.csproj                                     | Saga游戏中的数据库应用程序配置文件                             |
| SagaDB/SagaDB.csproj                                            | Saga游戏中的数据库应用程序配置文件                             |
| SagaLib/SagaLib.csproj                                           | Saga游戏中的库项目配置文件                                    |
| SagaLib/SagaLib_vs2008.csproj                                    | Saga游戏中的库项目配置文件                                    |