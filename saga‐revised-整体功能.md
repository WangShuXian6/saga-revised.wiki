
### 项目依赖关系：

1. `Saga.Shared.NetworkCore` 和 `Saga.Shared.Definitions` 没有依赖其他项目。
2. `Saga.Authentication` 依赖 `Saga.Shared.Definitions` 和 `Saga.Shared.NetworkCore`。
3. `Saga.Gateway` 依赖 `Saga.Shared.Definitions` 和 `Saga.Shared.NetworkCore`。
4. `Saga.Authentication.Data.Mysql` 和 `Saga.Map.Data.LuaQuest` 没有依赖其他项目。
5. `Saga.Map.Plugins` 和 `Saga.Map.Data.Mysql` 没有依赖其他项目。
6. `Saga.Map` 依赖 `Saga.Shared.Definitions` 和 `Saga.Shared.NetworkCore`。
7. `Saga.Tools.QuestIndexer`、`Saga.Tools.Tasks`、`Saga.Tools.TableRestruction`、`Saga.Tools.QuestExtractor`、`Saga.Tools.DBInstaller` 和 `Saga.Tools.DBEquipement` 没有依赖其他项目。
8. `Saga.Scripting` 依赖 `Saga.Map` 和 `Saga.Shared.Definitions`。

>这些依赖关系说明了各个项目之间的关系。要构建一个项目，你需要首先构建它所依赖的所有项目。例如，如果你想构建 `Saga.Authentication`，你需要首先构建 `Saga.Shared.Definitions` 和 `Saga.Shared.NetworkCore`。

### root

| 文件路径 | 功能描述 |
|--------|--------|
| SagaRevisided.sln | 一个解决方案文件，包含了多个项目，用于创建和管理角色扮演游戏的数据库，并提供认证系统、网关和数据访问库。 |
| SagaRevisided_Visual Studio 2008 Express.sln | 一个Visual Studio 2008 Express解决方案文件，包含了多个项目，用于创建和管理角色扮演游戏的数据库，并提供认证系统、网关和数据访问库。 |
| build.bat | 一个批处理脚本，用于自动构建saga-revised项目。 |
| Build.Cleanall.proj | MSBuild项目文件，用于清理构建生成的文件 |
| Build.Release.proj | MSBuild项目文件，用于构建和打包软件的发布版本 |
| Build.Development.proj | MSBuild项目文件，用于构建软件的开发版本 |
| build.sh | 构建脚本文件，用于生成项目的Mono项目 |
| README.md | 项目的说明文档，包含了项目的整体功能和使用说明 |
| CODE_OF_CONDUCT.md | 项目的行为准则文档，规定了项目参与者的行为标准 |
| SagaRevisided.vsmdi | 测试信息配置文件，用于存储测试信息 |


### Database
| 文件路径                                                      | 功能描述                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Database/Mysql/list_quests.sql | 创建并插入任务相关信息的数据表                                 |
| Database/Mysql/list_storage.sql | 创建储存容器信息的数据表                                       |
| Database/Mysql/login.sql | 创建用户登录信息的数据表                                       |
| Database/Mysql/list_worlds.sql | 创建存储世界信息的数据表                                       |
| Database/Mysql/list_discoveredmaps.sql | 创建记录已发现地图信息的数据表                                 |
| Database/Mysql/list_inventory.sql | 创建记录物品库存信息的数据表                                   |
| Database/Mysql/list_joblinformation.sql | 创建记录作业信息的数据表                                       |
| Database/Mysql/auction.sql | 创建记录拍卖品信息的数据表                                     |
| Database/Mysql/auction_comment.sql | 创建记录拍卖品评论信息的数据表                                 |
| Database/Mysql/characters.sql | 创建记录角色信息的数据表                                       |
| Database/Mysql/list_weaponary.sql | 创建记录武器信息的数据表                                       |
| Database/Mysql/list_eventparticipants.sql | 创建记录事件参与者信息的数据表                                 |
| Database/Mysql/list_specialskills.sql | 创建记录特殊技能信息的数据表                                   |
| Database/Mysql/list_queststates.sql | 创建记录任务状态信息的数据表                                   |
| Database/Mysql/list_additions.sql | 创建记录附加信息的数据表                                       |
| Database/Mysql/list_blacklist.sql | 创建记录黑名单信息的数据表                                     |
| Database/Mysql/list_worldcharacters.sql | 创建并管理角色扮演游戏的角色数据库表。 |
| Database/Mysql/Stored-Procedures.sql | 定义一些存储过程，用于查询可用任务和个人请求。 |
| Database/Mysql/list_eventrewards.sql | 创建并管理角色扮演游戏的事件奖励数据库表。 |
| Database/Mysql/list_zoneinformation.sql | 创建并管理角色扮演游戏的地图区域信息数据库表。 |
| Database/Mysql/list_equipment.sql | 创建并管理角色扮演游戏的装备数据库表。 |
| Database/Mysql/list_learnedskills.sql | 创建并管理角色扮演游戏的已学技能数据库表。 |
| Database/Mysql/list_questhistory.sql | 创建并管理角色扮演游戏的任务历史数据库表。 |
| Database/Mysql/list_friends.sql | 创建并管理角色扮演游戏的好友列表数据库表。 |
| Database/Mysql/list_acl.sql | 创建并管理角色扮演游戏的访问控制列表数据库表。 |
| Database/Mysql/list_maildata.sql | 创建并管理角色扮演游戏的邮件数据数据库表。 |


### BuildSchemes
| 文件路径 | 功能描述 |
|--------|--------|
| BuildSchemes/Mono.CSharp.targets | 一个MSBuild项目文件，用于构建saga-revised项目中的C#代码。 |
| BuildSchemes/common.targets | 一个MSBuild项目文件，用于构建saga-revised项目的通用目标和属性。 |
| BuildSchemes/build.documentation.proj | MSBuild项目文件，用于生成项目的文档 |

### Diagrams
| 文件路径 | 功能描述 |
|--------|--------|
| Diagrams/Quests.vsd | 一个Visio图表文件，用于展示角色扮演游戏中的任务设计和流程。 |
| Diagrams/Sequence diagrams.vsdd | 一个Visio图表文件，用于展示角色扮演游戏中的序列图设计和流程。 |
| Diagrams/Precache zone data.vsd | 一个Visio图表文件，用于展示角色扮演游戏中的数据预加载和处理流程。 |
| Diagrams/Channel-chat.vsd | 一个Visio图表文件，用于展示角色扮演游戏的频道聊天系统设计和流程。 |
| Diagrams/NpcPluginReference.vsd | 一个Visio图表文件，用于展示角色扮演游戏中NPC插件的参考和关系。 |
| Diagrams/Network-Setup.vsd | 一个Visio图表文件，用于展示角色扮演游戏中的网络设置和网络架构。 |
| Diagrams/Game Thread.vsd | 一个Visio图表文件，用于展示角色扮演游戏中的游戏线程和处理流程。 |
| Diagrams/Processing Queuees.vsd | 一个Visio图表文件，用于展示角色扮演游戏中的处理队列和数据流程。 |
| Diagrams/Managers setup.vsd | 一个Visio图标文件，用于展示角色扮演游戏中的管理者设置和流程图。 |
| Diagrams/plugin assembly core.vsd | 展示插件程序的组装图 |
| Diagrams/NpcSystem.vsd | 展示Npc系统的图表信息 |
| Diagrams/Addition Compiling.vsd | 展示添加编译的图表信息 |
| Diagrams/Movement Handlers.vsd | 展示运动处理程序的图表信息 |
| Diagrams/skill manager.vsd | 展示技能管理系统的图表信息 |
| Diagrams/MediumRefence.vsd | 展示相关媒体的图表信息 |
| Diagrams/Singleton with config.vsd | 展示配置文件中的单例模式 |


### Documentation
| 文件路径 | 功能描述 |
|--------|--------|
| Documentation/License.htm | 项目的许可文件，定义了授权和限制 |
| Documentation/Configuration.htm | 配置文件文档，定义了项目的配置方式 |


### Saga.Authentication
| 文件路径 | 功能描述 |
|--------|--------|
| Saga.Authentication/Saga.Authentication.csproj | Saga认证系统的C#项目文件。 |
| Saga.Authentication/app.config | 配置文件，用于配置身份验证模块的网络和数据库设置 |
| Saga.Authentication/ServerManager.cs | 管理服务器的类文件 |
| Saga.Authentication/Console.cs | 控制台程序类文件 |
|--------|--------|
| Saga.Authentication/Utils/app.config | 配置文件，用于配置身份验证模块的实用功能 |
| Saga.Authentication/Utils/Interfaces/IDatabase.cs | 定义与数据库交互的方法和功能 |
| Saga.Authentication/Utils/Structures/WorldInfo.cs | 定义世界信息的结构体 |
| Saga.Authentication/Utils/Structures/ServerInfo.cs | 定义服务器信息的结构体 |
| Saga.Authentication/Utils/Structures/CharInfo.cs | 定义角色信息的结构体 |
| Saga.Authentication/Utils/Structures/LoginResult.cs  | 存储登录结果相关的信息                     |
| Saga.Authentication/Utils/Misc/Pool.cs| 对象池化，管理对象的获取和释放               |
| Saga.Authentication/Utils/Misc/LoginSession.cs| 管理用户的登录会话信息                     |
| Saga.Authentication/Utils/Misc/Utillities.cs| 提供一些工具方法，如计算年龄等               |
| Saga.Authentication/Utils/Enumarations/server-status.cs | 定义服务器状态的枚举值                       |
| Saga.Authentication/Utils/Enumarations/LoginErrors.cs| 定义登录错误的枚举值                         |
|--------|--------|
| Saga.Authentication/Properties/SagaAuthentication.sdm | 配置文件，存储Saga身份验证项目的配置信息 |
| Saga.Authentication/Properties/Login.Designer.cs | 处理登录配置设置 |
| Saga.Authentication/Properties/Authentication.Designer.cs | 处理身份验证配置设置 |
| Saga.Authentication/Properties/AssemblyInfo.cs | 定义程序集的基本信息 |
| Saga.Authentication/Properties/Settings.Designer.cs | 处理应用程序的配置设置 |
|--------|--------|
| Saga.Authentication/Configuration/Config.Base.cs | 配置基类，定义了配置元素集合类 |
| Saga.Authentication/Configuration/Config.Manager.Database.cs | 配置管理器，用于配置数据库连接设置 |
| Saga.Authentication/Configuration/Config.Manager.Network.cs | 配置管理器，用于配置网络连接设置 |
|--------|--------|
| Saga.Authentication/Managers/Managers.NetworkService.cs | 网络服务管理器，处理网络连接 |
| Saga.Authentication/Managers/Managers.Database.cs | 数据库管理器，封装对数据库的操作 |
| Saga.Authentication/Managers/Managers.ConsoleCommands.cs | 控制台命令管理器，用于注册和处理控制台命令 |
|--------|--------|
| Saga.Authentication/Packets/0x01/SMSG_02_SERVERLIST.cs | 服务器列表消息类，用于处理服务器列表信息的传递 |
| Saga.Authentication/Packets/0x01/SMSG_04_CHARACTERLIST.cs | 角色列表消息类，用于处理角色列表信息的传递 |
| Saga.Authentication/Packets/0x01/SMSG_01_LOGINAWNSER.cs | 登录响应消息类，处理登录请求的响应 |
| Saga.Authentication/Packets/0x01/CMSG_05_CREATECHARACTER.cs | 处理客户端创建角色的数据包。                                   |
| Saga.Authentication/Packets/0x01/SMSG_05_CHARACTERDETAILS.cs | 处理角色详情的数据传输。                                       |
| Saga.Authentication/Packets/0x01/CMSG_02_REQUESTSERVERLIST.cs | 处理客户端请求服务器列表的数据包。                             |
| Saga.Authentication/Packets/0x01/SMSG_03_CREATECHARACTER.cs | 处理客户端创建角色的结果数据包。                               |
| Saga.Authentication/Packets/0x01/CMSG_08_DELETECHARACTER.cs | 处理客户端删除角色的数据包。                                   |
| Saga.Authentication/Packets/0x01/CMSG_06_REQUESTCHARACTERLIST.cs | 处理客户端请求角色列表的数据包。                               |
| Saga.Authentication/Packets/0x01/CMSG_01_REQUESTLOGIN.cs | 处理客户端请求登录的数据包。                                   |
| Saga.Authentication/Packets/0x01/CMSG_04_SELECTCHARACTER.cs | 处理客户端选择角色的数据包。                                   |
| Saga.Authentication/Packets/0x01/CMSG_07_REQUESTCHARACTERDETAILS.cs | 处理客户端请求角色详情的数据包。                               |
| Saga.Authentication/Packets/0x01/SMSG_06_DELETECHARACTER.cs | 处理服务器发送的角色删除结果的数据包。                         |
| Saga.Authentication/Packets/0x01/CMSG_03_SELECTSERVER.cs | 处理客户端选择服务器的数据包。                                 |
| Saga.Authentication/Packets/0x00/SMSG_FINDCHARACTERDETAILS.cs | 处理服务器发送的角色详情的数据包。                             |
| Saga.Authentication/Packets/0x00/SMSG_LOGIN.cs | 处理服务器发送的登录结果的数据包。                             |
| Saga.Authentication/Packets/0x00/CMSG_WORLDINSTANCE.cs | 处理与世界实例相关的数据包。                                   |
| Saga.Authentication/Packets/0x00/SMSG_SETSESSION.cs | 处理服务器发送的设置会话数据包。                               |
| Saga.Authentication/Packets/0x00/CMSG_FINDCHARACTERS.cs | 处理客户端查询角色信息的数据包。                               |
| Saga.Authentication/Packets/0x00/SMSG_INTERNAL_CHARACTERCREATE.cs | 向服务器发送角色创建的内部消息 |
| Saga.Authentication/Packets/0x00/SMSG_INTERNAL_CHARACTERDELETE.cs | 向服务器发送角色删除的内部消息 |
| Saga.Authentication/Packets/0x00/CMSG_INTERNAL_CHARDELETIONREPLY.cs | 处理角色删除回复的内部消息 |
| Saga.Authentication/Packets/0x00/SMSG_WORLDINSTANCEACK.cs | 处理世界实例连接的消息 |
| Saga.Authentication/Packets/0x00/SMSG_KILLSESSION.cs | 断开会话的消息 |
| Saga.Authentication/Packets/0x00/SMSG_PING.cs | 处理PING请求的消息 |
| Saga.Authentication/Packets/0x00/SMSG_ESTABLISHWORLDCONNECTION.cs | 处理建立世界连接的消息 |
| Saga.Authentication/Packets/0x00/CMSG_INTERNAL_CHARCREATIONREPLY.cs | 处理角色创建回复的内部消息 |
| Saga.Authentication/Packets/0x00/CMSG_PONG.cs | 处理PONG请求的消息 |
| Saga.Authentication/Packets/0x00/SMSG_FINDCHARACTERS.cs | 处理查找角色的消息 |
| Saga.Authentication/Packets/0x00/CMSG_RELEASESESSION.cs | 处理释放会话的消息 |
| Saga.Authentication/Packets/0x00/CMSG_FINDCHARACTERDETAILS.cs | 处理查找角色详细信息的消息 |
|--------|--------|
| Saga.Authentication/Network/InternalClient/InternalClient Maintaince.cs | 维护模式相关操作的内部客户端处理 |
| Saga.Authentication/Network/InternalClient/InternalClient Characters.cs | 角色相关操作的内部客户端处理 |
| Saga.Authentication/Network/InternalClient/InternalClient-Core.cs | 内部客户端的核心处理逻辑 |
| Saga.Authentication/Network/Client/Client--Core.cs | 客户端的核心处理逻辑 |
| Saga.Authentication/Network/Client/Client - Login.cs | 处理用户登录功能 |
| Saga.Authentication/Network/Client/Client - Server.cs | 处理服务器列表请求和选择功能 |
| Saga.Authentication/Network/Client/Client - Character.cs | 处理角色创建、选择和删除功能 |
| Saga.Authentication/Network/Internal Packets/SMSG_CHARACTERLOGIN.cs | 发送角色登录信息给客户端 |
| Saga.Authentication/Network/Internal Packets/CMSG_NETWORKADRESSIP.cs | 处理网络地址IP数据包 |
| Saga.Authentication/Network/Internal Packets/CMSG_CHARACTERLOGINREPLY.cs | 处理角色登录回复数据包 |
| Saga.Authentication/Network/Internal Packets/SMSG_SETRATES.cs | 发送设置速率信息给客户端 |
| Saga.Authentication/Network/Internal Packets/CMSG_RELEASERESOURCE.cs | 处理释放资源请求数据包 |




### Saga.Gateway
| 文件路径 | 功能描述 |
|--------|--------|
| Saga.Gateway/Saga.Gateway.csproj | Saga网关的 `C#` 项目文件。 |
| Saga.Gateway/app.config | 配置文件，用于配置网关模块的设置 |
| Saga.Gateway/Console/Console.cs | 网关服务器的控制台命令行界面              |
|--------|--------|
| Saga.Gateway/Configuration/Config.Base.cs| 定义基础配置类                               |
| Saga.Gateway/Configuration/Config.Manager.Network.cs| 定义网络配置管理类                           |
|--------|--------|
| Saga.Gateway/Packets/SMSG_UKNOWN2.cs| 定义未知类型2的发送消息的类                   |
| Saga.Gateway/Packets/SMSG_SENDKEY.cs| 定义发送密钥消息的类                         |
| Saga.Gateway/Packets/CMSG_SENDKEY.cs| 定义接收密钥消息的类                         |
| Saga.Gateway/Packets/SMSG_IDENTIFY.cs| 定义识别消息的类                             |
| Saga.Gateway/Packets/SMSG_UKNOWN3.cs| 定义未知类型3的发送消息的类                   |
| Saga.Gateway/Packets/CMSG_ESTABLISHWORLDCONNECTION.cs| 定义建立世界连接消息的类                     |
| Saga.Gateway/Packets/SMSG_UKNOWN.cs| 定义未知类型的发送消息的类                   |
| Saga.Gateway/Packets/CMSG_IDENTIFY.cs| 定义识别消息的类                             |
| Saga.Gateway/Packets/SMSG_SESSION_REPLY.cs | 处理网关会话回复的数据包                   |
| Saga.Gateway/Packets/CMSG_GUID.cs | 处理客户端GUID请求的数据包                 |
| Saga.Gateway/Packets/SMSG_LOGINAWNSER.cs | 处理登录响应的数据包                       |
| Saga.Gateway/Packets/CMSG_SESSION_REQUEST.cs | 处理会话请求的数据包                       |
| Saga.Gateway/Packets/SMSG_GUID.cs | 处理网关GUID数据包                         |
|--------|--------|
| Saga.Gateway/Network/GatewayClient.cs | 网关客户端的网络连接和数据处理             |
| Saga.Gateway/Network/WorldClient.cs | 世界客户端的网络连接和数据处理             |
| Saga.Gateway/Network/LoginClient.cs | 登录客户端的网络连接和数据处理             |
| Saga.Gateway/Network/Internal Packets/SMSG_RELEASEAUTH.cs | 处理授权释放回复的内部数据包               |
| Saga.Gateway/Network/Internal Packets/SMSG_NETWORKADRESSIP.cs | 处理网络地址IP回复的内部数据包             |
|--------|--------|
| Saga.Gateway/Properties/AssemblyInfo.cs | 记录程序集的元数据信息                     |
|--------|--------|
| Saga.Gateway/Utils/Definitions/NetworkManager.cs | 网络管理器，处理网络连接和错误              |
| Saga.Gateway/Utils/Misc/GatewayPool.cs | 管理网关客户端的连接池                     |
| Saga.Gateway/Utils/Misc/SessionPool.cs | 管理会话ID的连接池                         |

### Abstraction
| 文件路径                                                   | 功能                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Abstraction/Saga.Authentication.Data.Mysql/Saga.Authentication.Data.Mysql.csproj | Saga认证系统的MySQL数据访问库的C#项目文件。 |
|--------|--------|
| Abstraction/Saga.Map.Data.Mysql/Saga.Map.Data.Mysql.csproj | Saga地图系统的MySQL数据访问库的C#项目文件。 |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Mail.cs | 处理与邮件数据库交互的方法。                                   |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Friendlist.cs | 实现了处理玩家好友列表的方法。                                 |
| Abstraction/Saga.Map.Data.Mysql/_MysqlProvider.cs | 提供与MySQL数据库交互的公共方法，包含连接池和数据库操作等功能。 |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Events.cs | 处理与事件数据相关的方法，包括检索事件物品列表和删除事件物品等。 |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Auction.cs | 处理与拍卖相关的方法，比如注册、查询和删除拍卖物品等。         |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Plugin.cs | 提供与MySQL数据库交互的方法，处理插件相关的操作。               |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Setup.cs | 建立数据库连接和维护连接池的方法。                             |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.MysqlQueryProvider.cs | 实现了MySQL的查询提供程序，用于执行查询命令。                   |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Skills.cs | 处理与技能相关的方法，包括加载技能、获取已学习技能列表等。     |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Characters.cs | 实现与角色相关的数据读取和保存的功能                            |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Export.cs | 提供角色导出相关的功能                                       |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Quests.cs | 实现与任务相关的数据访问方法                                 |
| Abstraction/Saga.Map.Data.Mysql/MysqlProvider.Pool.cs | 创建和管理MySQL连接池的功能                                  |
| Abstraction/Saga.Map.Data.Mysql/Properties/AssemblyInfo.cs | 定义MySQL数据提供程序的程序集属性                            |
|--------|--------|
| Abstraction/Saga.Map.Plugins/Saga.Map.Plugins.csproj | Saga地图系统的插件库的C#项目文件。 |
| Abstraction/Saga.Map.Plugins/MultifileSpawnWorldObjects.cs | 实现多文件方式生成世界对象的功能                             |
| Abstraction/Saga.Map.Plugins/MultifileSpawnMultiWorldObjects.cs | 实现多文件方式生成多个世界对象的功能                         |
| Abstraction/Saga.Map.Plugins/Properties/AssemblyInfo.cs | 定义插件的程序集属性                                         |
| Abstraction/Saga.Map.Data.LuaQuest/LuaEvent.cs | 提供与Lua事件相关的功能                                      |
| Abstraction/Saga.Map.Data.LuaQuest/Saga.Map.Data.LuaQuest.csproj | Saga地图系统的Lua任务数据库访问库的C#项目文件。 |
| Abstraction/Saga.Map.Data.LuaQuest/LuaQuestProvider.cs | 实现与Lua任务相关的数据访问方法                             |
| Abstraction/Saga.Map.Data.LuaQuest/ScenarioLuaQuest.cs | 提供场景任务相关的功能                                       |
| Abstraction/Saga.Map.Data.LuaQuest/Properties/AssemblyInfo.cs | 定义Lua任务数据提供程序的程序集属性                          |
|--------|--------|
| Abstraction/Saga.Data.sln | 一个解决方案文件，包含了多个项目，用于创建和管理角色扮演游戏的数据库，并提供数据访问和插件功能。 |
|--------|--------|
| Abstraction/Saga.Authentication.Data.Mysql/MysqlProvider.Worlds.cs | 处理游戏世界数据的MySQL提供程序             |
| Abstraction/Saga.Authentication.Data.Mysql/_MysqlProvider.cs | 实现了与MySQL数据库交互的公共方法。                             |
| Abstraction/Saga.Authentication.Data.Mysql/MysqlProvider.Version.cs | 检查MySQL服务器版本和数据库字段的方法。                         |
| Abstraction/Saga.Authentication.Data.Mysql/MysqlProvider.Login.cs | 处理用户登录和验证的方法。                                     |
| Abstraction/Saga.Authentication.Data.Mysql/MysqlProvider.Setup.cs | 建立与MySQL数据库的连接，维护连接池的方法。                     |
| Abstraction/Saga.Authentication.Data.Mysql/MysqlProvider.Pool.cs | 实现一个连接池来管理MySQL数据库连接。                           |
| Abstraction/Saga.Authentication.Data.Mysql/Properties/AssemblyInfo.cs | 包含程序集的元数据信息，如版本号、标题、描述等。                |
|--------|--------|


### Saga.Scripting
| 文件名                                                      | 功能                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Saga.Scripting/Saga.Scripting.csproj | 一个C#项目文件，用于创建和管理角色扮演游戏的数据库，并提供认证系统、网关和数据访问库。 |
|--------|--------|
| Saga.Scripting/Forest of Echos/Trader.cs | 实现一个交易者角色的相关逻辑                                 |
| Saga.Scripting/Forest of Echos/Eglon.cs | 实现一个雕像角色，无法与角色进行交互                         |
|--------|--------|
| Saga.Scripting/Interfaces/OpenBox.cs | 定义一个接口，用于描述打开宝箱的功能                         |
|--------|--------|
| Saga.Scripting/Dummy Templates/NpcWithMysql.cs            | 将指定角色的积分数量从数据库中加载并保存到数据库中          |
|--------|--------|
| Saga.Scripting/Alfheim/Eglon.cs                  | 处理角色注册和注销事件，捕获并记录异常                          |
|--------|--------|
| Saga.Scripting/Templates/Blacksmith.Waynedi.cs             | 实现了黑匠的功能，创建和管理NPC功能，但具体功能未给出          |
|--------|--------|
| Saga.Scripting/Console/gmcommands.cs            | 提供游戏管理命令，如玩家传送、物品给予、时间重置等          |
| Saga.Scripting/Console/Console.WarpToNpc.cs         | 将指定玩家传送到指定NPC的位置                                |
|--------|--------|
| Saga.Scripting/Cave of Emir B2/Trader.cs | 实现Cave of Emir B2地图中的一个商人角色                       |
|--------|--------|
| Saga.Scripting/Properties/AssemblyInfo.cs | 包含程序集的元数据信息，如标题、描述和版本号等。 |
|--------|--------|
| Saga.Scripting/Zones/ShipZone.cs | 定义了一个船只区域类，具有处理角色离开区域的行为。 |
| Saga.Scripting/Zones/IndoorMap.cs | 定义了一个室内地图类，具有处理天气变化的功能。 |
|--------|--------|
| Saga.Scripting/Item - Templates/Templates.ActionObject.cs | 对于地图中的可以互动的物体，定义了一个名为ActionObject的类    |
| Saga.Scripting/Item - Templates/Templates.InteractiveItem.cs | 对于地图中的可以交互的物体，定义了一个名为InteractiveItem的类 |
| Saga.Scripting/Item - Templates/Templates.QuestBoard.cs | 定义了一个名为QuestBoard的类，用于显示任务面板                   |
| Saga.Scripting/Item - Templates/Templates.MailBox.cs | 定义了一个名为MailBox的类，用于处理与邮箱相关的功能               |
| Saga.Scripting/Item - Templates/Templates.KaftraMailbox.cs | 定义了一个名为KaftraMailbox的类，继承自MailBox，具有一些特定功能  |
| Saga.Scripting/Item - Templates/Templates.Book.cs | 定义了一个名为Book的类，表示一个交互式的书籍物品                |
|--------|--------|
| Saga.Scripting/Mobs - Templates/Class1.cs                  | 处理随机生成的怪物的行为，包括计算时间差、数学计算和人工智能处理 |
| Saga.Scripting/Mobs - Templates/Templates.RandomizedMonster.cs | 处理随机生成的怪物的行为，包括初始化、死亡等                  |
| Saga.Scripting/Mobs - Templates/Templates.FrozenMonster.cs     | 处理随机生成的怪物的行为，包括冻结状态的处理                  |
|--------|--------|
| Saga.Scripting/Npc - Templates/Template.Shop.cs                | 实现商店的功能，创建和管理NPC功能，但具体功能未给出          |
| Saga.Scripting/Npc - Templates/Template.Blacksmith.cs             | 实现铁匠的功能，创建和管理NPC功能，但具体功能未给出          |
| Saga.Scripting/Npc - Templates/Template.Warper.cs              | 实现传送NPC的功能，创建和管理NPC功能，但具体功能未给出        |
| Saga.Scripting/Npc - Templates/Template.Catheleya.cs           | 实现技能大师的功能，创建和管理NPC功能，但具体功能未给出      |
| Saga.Scripting/Npc - Templates/Template.Skillmaster.cs          | 实现技能大师的功能，创建和管理NPC功能，但具体功能未给出      |
| Saga.Scripting/Npc - Templates/Template.EquipmentTrader.cs      | 实现装备交易者的功能，创建和管理NPC功能，但具体功能未给出    |
| Saga.Scripting/Npc - Templates/Template.Ship.cs                | 实现船的功能，包括移动路径、移动速度和可见性控制等           |
| Saga.Scripting/Npc - Templates/Template.Kaftra.cs              | 实现特定NPC的功能，但具体功能未给出                          |
| Saga.Scripting/Npc - Templates/Template.Auctioneer.cs | 定义了一个拍卖师角色类，实现了拍卖师的初始化和交互行为。 |
| Saga.Scripting/Npc - Templates/Template.Npc.cs | 定义了一个通用的NPC角色类，包含初始化和交互行为的实现。 |
| Saga.Scripting/Npc - Templates/Template.Guide.cs | 定义了一个导游角色类，包含初始化和交互行为的实现。 |
| Saga.Scripting/Npc - Templates/Template.ShopableTrader.cs | 定义了一个可交易的商人角色类，具有初始化和交互行为的实现。 |
| Saga.Scripting/Npc - Templates/Template.Trader.cs | 定义了一个商人角色类，包含初始化和交互行为的实现。 |
|--------|--------|
| Saga.Scripting/Spells/Quest Items/Chonchon Fry Magic.cs | 实现了角色扮演游戏中Quest Items的"Chonchon Fry Magic"技能效果 |
| Saga.Scripting/Spells/Quest Items/Vadon Magic.cs | 实现了角色扮演游戏中Quest Items的"Vadon Magic"技能效果 |
| Saga.Scripting/Spells/Quest Items/ItemQuestStart.cs | 实现了角色扮演游戏中Quest Items的"ItemQuestStart"技能效果 |
| Saga.Scripting/Spells/Quest Items/Cornutus Magic.cs | 实现了角色扮演游戏中Quest Items的"Cornutus Magic"技能效果 |
| Saga.Scripting/Spells/Quest Items/Low Level Pukui Magic.cs | 实现了角色扮演游戏中Quest Items的"Low Level Pukui Magic"技能效果 |
| Saga.Scripting/Spells/Quest Items/Wicked Star Magic.cs | 实现了角色扮演游戏中Quest Items的"Wicked Star Magic"技能效果 |
|--------|--------|
| Saga.Scripting/Spells/Spells/Emoticons.cs  | 实现了一个技能，处理传入参数并设置一些结果属性。           |
| Saga.Scripting/Spells/Spells/Open Box.cs | 实现了一个技能，处理传入参数并执行一些操作。               |
|--------|--------|
| Saga.Scripting/Spells/Treasure Boxes/Dance Anima.cs| 实现了一个宝箱舞技能，处理传入参数并执行一些操作。         |
|--------|--------|
| Saga.Scripting/Spells/Potions/Wind potion.cs | 实现了一个风之药水技能，处理传入参数并执行一些操作。       |
| Saga.Scripting/Spells/Potions/Red potion.cs| 实现红色药水技能，提供额外功能                   |
| Saga.Scripting/Spells/Potions/Sweet Coctail.cs| 实现甜鸡尾酒技能，提供额外功能                   |
| Saga.Scripting/Spells/Potions/Blue Potion.cs| 实现蓝色药水技能，提供额外功能                   |
| Saga.Scripting/Spells/Potions/Con Potion.cs | 提供通用统计药水技能，处理相关统计逻辑             |
| Saga.Scripting/Spells/Potions/3 Minutes Rice Cake.cs| 提供3分钟年糕技能，处理使用年糕的相关逻辑            |
| Saga.Scripting/Spells/Potions/General potion (instant).cs| 提供通用即时药剂技能，处理相关逻辑                 |
| Saga.Scripting/Spells/Potions/White Potion.cs| 提供白色药水技能，处理使用白色药水的相关逻辑            |
| Saga.Scripting/Spells/Potions/Adventurer Potion.cs| 提供冒险者药水技能，处理使用冒险者药水的相关逻辑           |
| Saga.Scripting/Spells/Potions/Yellow potion.cs | 实现黄色药水技能，提供额外功能                   |
| Saga.Scripting/Spells/Potions/Transparent Potion.cs| 提供透明药水技能，处理使用透明药水的相关逻辑             |
| Saga.Scripting/Spells/Potions/Swift Potion.cs | 实现迅捷药水技能，提供额外功能                   |
| Saga.Scripting/Spells/Potions/Coffee Milk.cs| 提供咖啡牛奶技能，处理相关逻辑                   |
|--------|--------|
| Saga.Scripting/Spells/Spells General/Barefists.cs|实现角色拳击技能的效果和逻辑。|
| Saga.Scripting/Spells/Spells General/Promise Stone.cs|实现使用"promise stone"技能时传送到保存位置的功能。|
| Saga.Scripting/Spells/Spells General/MonsterNormalAttack.cs|定义怪物的普通攻击行为。|
| Saga.Scripting/Spells/Spells General/Curse.cs|实现角色诅咒技能的效果和逻辑。|
|---小丑---|--------|
| Saga.Scripting/Spells/Spells Clown/Self Heal.cs | 提供一个小丑角色自我治疗的魔法技能                           |
| Saga.Scripting/Spells/Spells Clown/Fresh Air.cs| 实现了一个技能，接收一个参数并对其进行处理。               |
| Saga.Scripting/Spells/Spells Clown/Supportive Stance.cs| 实现了一个技能，处理传入参数的上下文为"SkillToggle"的情况。   |
|--初心者---|--------|
| Saga.Scripting/Spells/Spells Novice/Insight Strike.cs | 实现了一个技能，处理传入参数的类型并对其进行操作。           |
| Saga.Scripting/Spells/Spells Novice/Power Strike.cs| 实现了一个技能，处理传入参数的发送者和目标，并进行一些操作。 |
| Saga.Scripting/Spells/Spells Novice/Martial Arts.cs| 实现了一个技能，处理传入参数并执行一些逻辑。               |
| Saga.Scripting/Spells/Spells Novice/Short sword.cs | 实现了一个技能，处理传入参数的发送者和目标，并进行一些操作。 |
| Saga.Scripting/Spells/Spells Novice/Act Dead.cs | 实现了一个技能，处理传入参数并执行一些操作。               |
| Saga.Scripting/Spells/Spells Novice/Chakraa Breath.cs| 实现了一个技能，处理传入参数并执行一些操作。               |
| Saga.Scripting/Spells/Spells Novice/Improved Combo.cs | 实现了一个技能，处理传入参数并执行一些操作。               |
| Saga.Scripting/Spells/Spells Novice/Quick Blow.cs| 实现了一个技能，处理传入参数并执行一些操作。               |
| Saga.Scripting/Spells/Spells Novice/Quickhit.cs | 实现了一个技能，处理传入参数的发送者和目标，并执行一系列操作。 |
| Saga.Scripting/Spells/Spells Novice/Tension.cs | 实现了一个技能，处理传入参数并执行一些操作。               |
|---刺客---|--------|
| Saga.Scripting/Spells/Spells Thief/Manhood Breaker.cs| 实现刺客技能“断子绝孙”，处理相关逻辑              |
| Saga.Scripting/Spells/Spells Thief/Venom Coat.cs | 实现刺客技能“毒涂披风”，处理相关逻辑              |
| Saga.Scripting/Spells/Spells Thief/Rapid Run.cs | 实现刺客技能“疾行术”，处理相关逻辑                |
| Saga.Scripting/Spells/Spells Thief/Fatal Contract.cs| 实现刺客技能“致命契约”，处理相关逻辑               |
| Saga.Scripting/Spells/Spells Thief/Assassination Stance.cs | 实现刺客职业中的刺杀姿态技能。 |
| Saga.Scripting/Spells/Spells Thief/Armor Smash.cs | 实现刺客职业中的破甲技能。 |
| Saga.Scripting/Spells/Spells Thief/Disguise.cs | 实现刺客职业中的伪装技能。 |
| Saga.Scripting/Spells/Spells Thief/Shadow Step.cs | 实现刺客职业中的影袭技能。 |
|---剑士---|--------|
| Saga.Scripting/Spells/Spells Swordsman/Quicken Attack.cs | 实现剑士职业中的加速攻击技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Provoke.cs | 实现剑士职业中的嘲讽技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Internal Injury.cs | 实现剑士职业中的内伤技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Long sword.cs | 实现剑士职业中的长剑技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Courageous Assault.cs | 实现剑士职业中的勇猛突击技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Charge Attack.cs | 实现剑士职业中的冲锋攻击技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Magnum Break.cs | 实现剑士职业中的魔力爆裂技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Poking.cs | 实现剑士职业中的戳刺技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Shield Charge.cs | 实现剑士职业中的盾击技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Mocking Blow.cs | 实现剑士职业中的嘲弄打击技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Shield Block.cs | 实现剑士职业中的盾牌格挡技能。 |
| Saga.Scripting/Spells/Spells Swordsman/Defensive Stance.cs | 实现剑士职业中的防御姿态技能。 |
|---士兵---|--------|
| Saga.Scripting/Spells/Spells Recruit/Luring Shot.cs|实现招募技能"Luring Shot"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Tracking.cs|实现追踪技能的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Freezing Shot.cs|实现冻结射击技能的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Final Blow.cs|实现招募技能"Final Blow"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Designation.cs|实现指定技能的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Aiming Shot.cs|实现瞄准射击技能的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Dampflinte.cs|实现招募技能"Dampflinte"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Flinte Slam.cs|实现招募技能"Flinte Slam"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Disarm.cs|实现招募技能"Disarm"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Polleo Shot.cs|实现招募技能"Polleo Shot"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Piercing Shot.cs|实现招募技能"Piercing Shot"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Rotating FireShot.cs|实现招募技能"Rotating FireShot"的效果和逻辑。|
| Saga.Scripting/Spells/Spells Recruit/Focus Shot.cs| 实现了角色扮演游戏中Recruit职业的"Focus Shot"技能效果 |
| Saga.Scripting/Spells/Spells Recruit/Predator Focus.cs | 实现了角色扮演游戏中Recruit职业的"Predator Focus"技能效果 |
| Saga.Scripting/Spells/Spells Recruit/Bayonet Stance.css | 实现了角色扮演游戏中Recruit职业的"Bayonet Stance"技能效果 |
|--魔法师---|--------|
| Saga.Scripting/Spells/Spells Enchanter/Fire Bolt.cs | 实现了角色扮演游戏中Enchanter职业的"Fire Bolt"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Armor Blessing.cs | 实现了角色扮演游戏中Enchanter职业的"Armor Blessing"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Meditation.cs | 实现了角色扮演游戏中Enchanter职业的"Meditation"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Thunder Resistance.cs | 实现了角色扮演游戏中Enchanter职业的"Thunder Resistance"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Swordstick.cs | 实现了角色扮演游戏中Enchanter职业的"Swordstick"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Ice Arrow.cs | 实现了角色扮演游戏中Enchanter职业的"Ice Arrow"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Heal.cs | 实现了角色扮演游戏中Enchanter职业的"Heal"技能效果 |
| Saga.Scripting/Spells/Spells Enchanter/Memorize.cs | 实现Enchanter职业的一种技能，将技能使用事件的结果设置为无伤害，并将伤害值设为0 |
| Saga.Scripting/Spells/Spells Enchanter/Fire Resistance.cs | 实现Enchanrter职业的一种技能，用于处理与火焰抗性有关的事件       |
| Saga.Scripting/Spells/Spells Enchanter/Sinister Strike.cs | 实现Enchanrter职业的一种技能，处理与Sinister Strike有关的事件   |
| Saga.Scripting/Spells/Spells Enchanter/Weapon Blessing.cs | 实现Enchanrter职业的一种技能，给予角色武器祝福效果               |
| Saga.Scripting/Spells/Spells Enchanter/Lightning Strike.cs | 实现Enchanrter职业的一种技能，处理与Lightning Strike有关的事件 |
| Saga.Scripting/Spells/Spells Enchanter/Mental Training.cs | 实现Enchanrter职业的一种技能，处理与心灵训练有关的事件         |
| Saga.Scripting/Spells/Spells Enchanter/Ice Resistance.cs | 实现Enchanrter职业的一种技能，处理与冰冷抗性有关的事件         |
| Saga.Scripting/Spells/Spells Enchanter/Mental Power.cs | 实现Enchanrter职业的一种技能，处理与心灵力量有关的事件         |
| Saga.Scripting/Spells/Spells Enchanter/Sword Stick Stance.cs | 实现Enchanrter职业的一种技能，处理与Sword Stick Stance有关的事件 |


### Data


|文件路径|功能描述|
|---|---|
|Data/spell_data.xml|存储了法术数据的XML文件|
|Data/item_data.xml|存储了物品数据的XML文件|
|Data/Addition_t.xml|未能提供功能描述|
|Data/portal_data.xml|记录了不同地图之间传送门的关系和位置|
| Data/portal_data.csv          | 存储地图中位置之间的连接关系和坐标信息        |
| Data/npc_templates.csv        | 存储NPC模板的数据                   |
| Data/weapon_data.csv          | 存储武器的相关数据                   |
| Data/eventlist.csv            | 存储事件的列表                     |
| Data/addition_reference.csv   | 存储功能、描述和标识符的列表              |
| Data/skill_reference.csv      | 存储技能的ID和功能                  |
| Data/item_templates.csv       | 存储物品模板的信息                   |
| Data/character-template.csv                        | 存储角色模板数据     |
| Data/warp_data.csv                                 | 存储传送点数据       |
| Data/zone_data.csv                                 | 存储地区数据         |
| Data/experience.csv                                | 存储经验等级数据     |
|---|---|
| Data/mobskills/default.xml                             | 存储游戏怪物技能的默认配置                                 |
|---|---|
|Data/shops/1017.xml|未能提供功能描述|
|Data/shops/1000.xml|存储了特定商店商品信息的XML文件|
|Data/shops/Catheleya.xml|未能提供功能描述|
|Data/shops/1062.xml|未能提供功能描述|
|Data/shops/1251.xml|未能提供功能描述|
|Data/shops/1049.xml|存储了特定商店商品信息的XML文件|
|Data/shops/1051.xml|未能提供功能描述|
|Data/shops/1337.xml|记录了特定商店商品信息的XML文件|
|Data/shops/1001.xml|存储了特定商店商品信息的XML文件|
|Data/shops/1022.xml|未能提供功能描述|
|Data/shops/1316.xml|未能提供功能描述|
|Data/shops/1225.xml|存储了特定商店商品信息的XML文件|
| Data/shops/1005.xml            | 存储和处理商店1005的商品数据        |
| Data/shops/1011.xml            | 存储和处理商店1011的商品数据        |
| Data/shops/1018.xml            | 存储和处理商店1018的商品数据        |
| Data/shops/1254.xml            | 存储和处理商店1254的商品数据        |
| Data/shops/1213.xml            | 存储和处理商店1213的商品数据        |
| Data/shops/1021.xml            | 存储和处理商店1021的商品数据        |
| Data/shops/1006.xml            | 存储和处理商店1006的商品数据        |
| Data/shops/1007.xml            | 存储和处理商店1007的商品数据        |
| Data/shops/1026.xml            | 存储和处理商店1026的商品数据        |
| Data/shops/1343.xml            | 存储和处理商店1343的商品数据        |
|---|---|
| Data/Guides/1062.xml           | 存储和处理游戏指南1062的相关数据      |
| Data/Guides/1166.xml           | 存储和处理游戏指南1166的相关数据      |
| Data/Guides/1092.xml           | 存储和处理游戏指南1092的相关数据      |
| Data/Guides/1097.xml           | 存储和处理游戏指南1097的相关数据      |
| Data/Guides/1072.xml           | 存储和处理游戏指南1072的相关数据      |
| Data/Guides/1075.xml           | 存储和处理游戏指南1075的相关数据      |
| Data/Guides/1064.xml | 存储游戏指南数据 |
| Data/Guides/1094.xml | 存储游戏地图和NPC信息，用于导航指南 |
| Data/Guides/1098.xml | 存储游戏指南数据，包括地图和NPC的信息 |
| Data/Guides/1096.xml | 存储游戏角色移动指南数据 |
| Data/Guides/1093.xml | 存储游戏指南数据，包括地图和NPC的信息 |
| Data/Guides/1083.xml | 存储特定任务的游戏指南数据 |
| Data/Guides/1065.xml | 存储游戏指南数据，包括地图和NPC的信息 |
|---|---|
| Data/dialogtemplates/1205.xml | 存储对话模板数据 |
| Data/dialogtemplates/1185.xml | 存储拍卖师对话模板数据 |
| Data/dialogtemplates/1320.xml | 存储拍卖师对话模板和信息 |
| Data/dialogtemplates/1322.xml | 存储拍卖师对话模板和信息 |
| Data/dialogtemplates/1080.xml | 存储对话模板数据 |
| Data/dialogtemplates/1085.xml | 存储对话模板数据 |
| Data/dialogtemplates/1313.xml | 存储对话模板和信息的数据 |
| Data/dialogtemplates/1214.xml | 存储特定NPC对话模板数据 |
| Data/dialogtemplates/1294.xml | 存储基本NPC对话模板数据 |
| Data/dialogtemplates/1160.xml | 存储了指定角色的闲聊和日常对话的模板编号 |
| Data/dialogtemplates/1000.xml | 包含了一些对话模板的定义 |
| Data/dialogtemplates/Catheleya.xml | 存储了Catheleya角色的对话模板编号 |
| Data/dialogtemplates/1095.xml | 为一个基本NPC定义了闲聊和日常对话的模板编号 |
| Data/dialogtemplates/1318.xml | 定义了拍卖师角色的对话模板编号 |
| Data/dialogtemplates/1062.xml | 存放了三个对话模板的编号值 |
| Data/dialogtemplates/1008.xml | 包含了一组对话类型和相应编号值的配置信息 |
| Data/dialogtemplates/ 1280.xml | 存储了一个NPC的对话模板信息 |
| Data/dialogtemplates/1201.xml | 包含了拍卖师角色对话模板的编号 |
| Data/dialogtemplates/1203.xml | 保存了拍卖系统的对话模板配置信息 |
| Data/dialogtemplates/1153.xml | 包含了名为Catheleya的NPC的对话模板信息 |
| Data/dialogtemplates/1166.xml | 定义了一个基本NPC的对话模板信息 |
| Data/dialogtemplates/1068.xml | 包含了一些与对话模板相关的信息 |
| Data/dialogtemplates/1004.xml | 包含了一个NPC的对话模板信息 |
| Data/dialogtemplates/1251.xml | 存储了拍卖师角色的对话模板的编号 |
| Data/dialogtemplates/1325.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1049.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1077.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1024.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1190.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1204.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1259.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1060.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1121.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1150.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1054.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1200.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1158.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1140.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/1092.xml | 存储游戏中不同角色的对话模板配置信息                |
| Data/dialogtemplates/Warper.xml | 存储游戏中不同角色的对话模板配置信息               |
| Data/dialogtemplates/blacksmith.xml                          | 存储黑铁匠商店的对话模板配置信息                             |
| Data/dialogtemplates/1193.xml                                | 存储特定场景下的对话模板优先级配置信息                         |
| Data/dialogtemplates/1324.xml                                | 存储特定角色的对话模板优先级配置信息                           |
| Data/dialogtemplates/1151.xml                                | 存储不同对话场景的对话模板分数值配置信息                       |
| Data/dialogtemplates/1184.xml                                | 存储对话模板的ID和优先级配置信息                               |
| Data/dialogtemplates/1081.xml                                | 存储不同对话场景的对话模板数值配置信息                         |
| Data/dialogtemplates/1194.xml                                | 存储拍卖师的对话模板优先级配置信息                             |
| Data/dialogtemplates/1051.xml                                | 存储某角色的不同对话场景模板数值配置信息                       |
| Data/dialogtemplates/1279.xml                                | 存储多个对话模板的优先级配置信息                               |
| Data/dialogtemplates/1012.xml                                | 存储NPC的对话模板ID配置信息                                   |
| Data/dialogtemplates/1001.xml                                | 存储NPC的对话和交互行为配置信息                               |
| Data/dialogtemplates/1053.xml                                | 存储技能相关的对话模板配置信息                                 |
| Data/dialogtemplates/1156.xml                                | 存储特定NPC的对话模板数值配置信息                             |
| Data/dialogtemplates/1078.xml                                | 存储NPC对话模板的数值配置信息                                 |
| Data/dialogtemplates/1059.xml                                | 存储NPC对话模板的数值配置信息                                 |
| Data/dialogtemplates/1135.xml                                | 存储特定NPC的对话模板编号信息                                 |
| Data/dialogtemplates/1089.xml | 存储游戏中不同角色的对话模板配置信息 |
| Data/dialogtemplates/1144.xml | 定义基本非玩家角色的对话模板编号 |
| Data/dialogtemplates/1192.xml | 存储NPC的闲聊和日常对话的模板编号 |
| Data/dialogtemplates/1009.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1163.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1097.xml | 存储NPC的闲聊和日常对话的模板编号 |
| Data/dialogtemplates/1136.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1022.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1183.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1260.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1211.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1167.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1099.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1072.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1264.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1073.xml | 存储NPC的对话模板编号 |
| Data/dialogtemplates/1058.xml | 存储游戏中拍卖师的对话模板配置信息。 |
| Data/dialogtemplates/1229.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1179.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1071.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1164.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1182.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1014.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1257.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1170.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1005.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1066.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1075.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1011.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1319.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1082.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/1010.xml | 存储游戏中某个角色的对话模板配置信息。 |
| Data/dialogtemplates/Basic.xml               | 存储角色对话模板配置信息                                     |
| Data/dialogtemplates/1003.xml                | 包含NPC对话的基本模板                                         |
| Data/dialogtemplates/1168.xml                | 定义了一个具有特定对话属性值的NPC                              |
| Data/dialogtemplates/1094.xml                | 包含一个角色对话的模板信息                                   |
| Data/dialogtemplates/1314.xml                | 包含了游戏中对话模板的配置信息                               |
| Data/dialogtemplates/1254.xml                | 包含与拍卖行相关的对话模板的配置信息                         |
| Data/dialogtemplates/1177.xml                | 定义了一个拍卖师对象，并包含了对话模板的编号                   |
| Data/dialogtemplates/1155.xml                | 定义了一个NPC对话模板，指定了对话的ID                         |
| Data/dialogtemplates/1267.xml                | 包含有关拍卖行的对话模板的信息                               |
| Data/dialogtemplates/1272.xml                | 定义了一个拍卖师角色的对话模板                               |
| Data/dialogtemplates/1098.xml                | 定义了一个角色的对话模板                                     |
| Data/dialogtemplates/1021.xml                | 定义了一个拍卖师的对话模板                                   |
| Data/dialogtemplates/1006.xml                | 包含不同的对话类型和对话模板编号                             |
| Data/dialogtemplates/1007.xml                | 定义了一个Basicnpc对话模板，包含了不同的子元素和对应的值     |
| Data/dialogtemplates/1326.xml                | 包含对话模板的XML文件，其中定义了对话模板的编号               |
| Data/dialogtemplates/1315.xml                | 包含对话模板的XML文件，其中定义了对话模板的编号               |
| Data/dialogtemplates/1231.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1181.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1057.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1323.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1026.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1067.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1253.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1171.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1263.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1050.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1262.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1274.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/auction.xml | 存储和配置拍卖相关的对话模板 |
| Data/dialogtemplates/1154.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1276.xml | 存储和配置游戏中不同角色之间的对话模板 |
| Data/dialogtemplates/1023.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1152.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1096.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1013.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/kaftra.xml | 存储和配置游戏中角色之间的对话和拍卖相关的对话模板 |
| Data/dialogtemplates/1273.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1223.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1292.xml | 存储和配置游戏中NPC的对话模板和拍卖相关的对话模板 |
| Data/dialogtemplates/1196.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1056.xml | 存储和配置游戏中拍卖相关的对话模板 |
| Data/dialogtemplates/1228.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1261.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1258.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1216.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1230.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1090.xml | 存储和配置游戏中某个角色的对话模板 |
| Data/dialogtemplates/1209.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1076.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1226.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1287.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1215.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1178.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1278.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1093.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1074.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1055.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1210.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1343.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1083.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/1159.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
| Data/dialogtemplates/Shop.xml           | 存储和配置商店的对话模板                                       |
| Data/dialogtemplates/1065.xml           | 存储和配置游戏中角色之间的对话模板和拍卖相关的对话模板       |
|---|---|
| Data/warpers/1284.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1338.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1300.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1294.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1302.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1311.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1308.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1002.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1304.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1281.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1280.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1307.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1290.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1306.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1299.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1270.xml | 存储和配置游戏中角色之间的对话模板 |
| Data/warpers/1279.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1297.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1312.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1301.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1282.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1289.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1305.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1285.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1296.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1303.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1272.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1298.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1295.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1309.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1274.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1276.xml      | 存储角色对话模板的XML文件               |
| Data/warpers/1283.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1273.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1292.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1310.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1288.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1286.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1293.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1271.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1287.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/1278.xml                                | 存储游戏角色之间的对话模板配置                             |
| Data/warpers/50004.xml                               | 描述船只的航行路径和设置                                   |
| Data/warpers/50002.xml                               | 描述船只的航行路径和设置                                   |
| Data/warpers/50001.xml                               | 描述船只的航行路径和设置                                   |
| Data/warpers/50003.xml                               | 描述船只的航行路径和设置                                   |
| Data/warpers/10407.xml                               | 存储具体怪物技能的配置                                     |
|---|---|
| Data/traders/1320.xml        | 存储了特定交易者的对话模板                                   |
| Data/traders/1322.xml        | 存储了特定交易者的船只航行路径配置                           |
| Data/traders/1017.xml        | 存储了特定交易者的游戏怪物技能配置                           |
| Data/traders/1313.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1336.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1000.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1318.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1335.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1325.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1321.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1324.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1329.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1331.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1001.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1333.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1022.xml        | 存储了特定交易者的交易、生产和补充信息                       |
| Data/traders/1229.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1334.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1005.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1011.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1319.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1018.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1328.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1314.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1254.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1332.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1327.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1021.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1006.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1007.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1326.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1315.xml                   | 存储和配置特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1323.xml         | 存储特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1026.xml         | 存储特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1317.xml         | 存储特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1228.xml         | 存储特定交易者的对话模板、船只航行路径和怪物技能 |
| Data/traders/1090.xml         | 存储特定交易者的对话模板、船只航行路径和怪物技能 |
|---|---|
| Data/bookstore/1049.xml       | 存储书店的商品清单                   |
| Data/bookstore/1053.xml       | 存储书店的商品清单                   |
| Data/bookstore/1050.xml       | 存储书店的商品清单                   |
| Data/bookstore/1243.xml       | 存储书店的商品清单                   |
|---|---|
| Data/mob-spawns/Prontera Northwest Field.csv        | 存储怪物生成点数据   |
| Data/mob-spawns/Alfheim Forest.csv                  | 存储怪物生成点数据   |
| Data/mob-spawns/Prontera Culverts.csv               | 存储怪物生成点数据   |
| Data/mob-spawns/Alfheim poro island.csv             | 存储怪物生成点数据   |
| Data/mob-spawns/adventures_trainingsground.csv      | 存储怪物生成点数据   |
| Data/mob-spawns/Prontera South East Field.csv       | 存储怪物生成点数据   |
| Data/mob-spawns/cognito_westfield.csv               | 存储怪物生成点数据   |
| Data/mob-spawns/cognito_eastfield.csv               | 存储怪物生成点数据   |
| Data/mob-spawns/Cave of Emir B1.csv                 | 存储怪物生成点数据   |
| Data/mob-spawns/outside_hodehimes.csv               | 存储怪物生成点数据   |
| Data/mob-spawns/Prontera Southwest Field.csv        | 存储怪物生成点数据   |
| Data/mob-spawns/Echo of Forests.csv                 | 存储怪物生成点数据   |
| Data/mob-spawns/Cave of Emir B3.csv | 描述Cave of Emir B3地图中的怪物生成点 |
| Data/mob-spawns/Cave of Emir B2.csv | 描述Cave of Emir B2地图中的怪物生成点 |
| Data/mob-spawns/adventures-traininsground.csv | 描述冒险训练场地图中的怪物生成点 |
| Data/mob-spawns/Pronerta.csv | 描述Pronerta地图中的怪物生成点 |
| Data/mob-spawns/Alfheim Dungeon.csv | 描述Alfheim Dungeon地图中的怪物生成点 |
| Data/mob-spawns/Blue Echo.csv | 描述Blue Echo地图中的怪物生成点 |
| Data/mob-spawns/Cognito Dungeon.csv | 描述Cognito Dungeon地图中的怪物生成点 |
|---|---|
| Data/item-spawns/Cognito Harbor.csv | 描述Cognito Harbor地图中的物品生成点 |
| Data/item-spawns/hodehimes.csv | 描述hodehimes地图中的物品生成点 |
| Data/item-spawns/adventures_trainingsground.csv | 描述冒险训练场地图中的物品生成点 |
| Data/item-spawns/Cognito West Field.csv | 描述Cognito West Field地图中的物品生成点 |
| Data/item-spawns/Southeast of Prontera.csv | 描述Prontera地图的东南方向的物品生成点 |
| Data/item-spawns/outside_hodehimes.csv | 描述hodehimes地图外部的物品生成点 |
| Data/item-spawns/Prontera.csv | 描述Prontera地图中的物品生成点 |
| Data/item-spawns/Alfheim.csv | 描述Alfheim地图中的物品生成点 |
| Data/item-spawns/Cognito Town.csv | 描述Cognito Town地图中的物品生成点 |
| Data/item-spawns/Adventurers Training Center.csv | 存储游戏中地图中"Adventurers Training Center"的物品生成点和相关信息 |
| Data/item-spawns/Cognito East Field.csv | 存储游戏中地图中"Cognito East Field"的物品生成点和相关信息    |
| Data/item-spawns/Northwest of Prontera.csv | 存储游戏中地图中"Northwest of Prontera"的物品生成点和相关信息 |
|---|---|
| Data/npc-spawns/Cognito Harbor.csv   | 存储游戏中地图中"Cognito Harbor"的NPC生成点和相关信息         |
| Data/npc-spawns/Alfheim Forest.csv   | 存储游戏中地图中"Alfheim Forest"的NPC生成点和相关信息         |
| Data/npc-spawns/hodehimes.csv        | 存储游戏中地图中"hodehimes"的NPC生成点和相关信息              |
| Data/npc-spawns/adventures_trainingsground.csv | 存储游戏中地图中"adventures_trainingsground"的NPC生成点和相关信息 |
| Data/npc-spawns/Cognito West Field.csv | 存储游戏中地图中"Cognito West Field"的NPC生成点和相关信息      |
| Data/npc-spawns/Southeast of Prontera.csv | 存储游戏中地图中"Southeast of Prontera"的NPC生成点和相关信息 |
| Data/npc-spawns/outside_hodehimes.csv | 存储游戏中地图中"outside_hodehimes"的NPC生成点和相关信息       |
| Data/npc-spawns/Prontera.csv         | 存储游戏中地图中"Prontera"的NPC生成点和相关信息               |
| Data/npc-spawns/Southwest of Prontera.csv | 存储游戏中地图中"Southwest of Prontera"的NPC生成点和相关信息 |
| Data/npc-spawns/Alfheim.csv          | 存储游戏中地图中"Alfheim"的NPC生成点和相关信息                |
| Data/npc-spawns/Emir Cave Lv2.csv    | 存储游戏中地图中"Emir Cave Lv2"的NPC生成点和相关信息          |
| Data/npc-spawns/Cognito Town.csv     | 存储游戏中地图中"Cognito Town"的NPC生成点和相关信息           |
| Data/npc-spawns/Adventurers Training Center.csv | 存储游戏中地图中"Adventurers Training Center"的NPC生成点和相关信息 |
| Data/npc-spawns/Alfheim Poro Island.csv           | 存储着阿尔胡姆波罗岛地图上NPC生成点和相关信息的文件  |
| Data/npc-spawns/Cognito East Field.csv              | 存储着认知东区地图上NPC生成点和相关信息的文件              |
| Data/npc-spawns/Northwest of Prontera.csv    | 存储着普隆德拉西北区地图上NPC生成点和相关信息的文件  |
| Data/npc-spawns/Forest of Echoes.csv                   | 存储着回声之森地图上NPC生成点和相关信息的文件                |
|---|---|
| Data/Scenario.Quests/2.lua                                    | 管理任务的开始、完成和步骤等功能的Lua脚本文件         |
| Data/Scenario.Quests/1.lua                                     | 管理任务的开始、进行和完成状态的Lua脚本文件                 |
|---|---|
| Data/Events/4.lua                                                     | 调用Saga.Participate函数的Lua脚本文件                                  |
| Data/Events/2.lua                                                     | 调用Saga.Rewards函数的Lua脚本文件                                     |
| Data/Events/3.lua                                                     | 包含了一个完整的任务系统的Lua脚本文件                                 |
|---|---|


#### Data.npc-loots
>这些文件定义了游戏中NPC掉落的物品集合，每个物品都有一个掉落概率和一个物品ID

| 文件名                                    | 功能描述                                                         |
| ----------------------------------------- | ------------------------------------------------------------ |
| npc-loots/10302.xml                                 | 定义战利品集合，包含掉落概率和物品ID                           |
| npc-loots/10260.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10343.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10028.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10199.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10056.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/48.xml                                    | 包含一个掉落物品的信息，有掉落概率和物品ID                     |
| npc-loots/10204.xml                                 | 未提供具体代码实现，内容为空。                                 |
| npc-loots/10367.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10368.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/50004.xml                                 | 未提供具体代码实现，内容为空。                                 |
| npc-loots/10338.xml                                 | 定义了一组掉落物品，每个物品具有掉落概率和物品ID               |
| npc-loots/10335.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10246.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10280.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10033.xml                                 | 包含掉落物品的信息，每个物品有掉落概率和物品ID                 |
| npc-loots/10089.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10444.xml                        | 没有功能描述，内容为空                               |
| npc-loots/10346.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10088.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10303.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10118.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10282.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10281.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10332.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10209.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10415.xml                        | 定义NPC掉落的战利品集合，但内容为空                    |
| npc-loots/10185.xml                        | 定义NPC掉落的战利品集合，但内容为空                    |
| npc-loots/10139.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10251.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10149.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10072.xml                        | 定义NPC掉落的战利品集合，包括物品的掉落概率和物品ID |
| npc-loots/10301.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10425.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10405.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10182.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10436.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10042.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10403.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10242.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10210.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10293.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10008.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10361.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10022.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/40000.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10108.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10144.xml | 定义NPC的掉落战利品集合，包括概率和物品ID                       |
| npc-loots/10438.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10321.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10352.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10429.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10370.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10259.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10114.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10146.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10253.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10265.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10330.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10380.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10394.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10333.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10328.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10109.xml       | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。           |
| npc-loots/10401.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10045.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10078.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10023.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10175.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10064.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10240.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10132.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10392.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10228.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10015.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10385.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/49998.xml     | 无具体功能描述                                 |
| npc-loots/10225.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10263.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10111.xml     | 定义和配置NPC的掉落战利品集合                     |
| npc-loots/10297.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10278.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10215.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10147.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10269.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10427.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10399.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10012.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10198.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10110.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10421.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10083.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10339.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10098.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10256.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10475.xml                      | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10026.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10090.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10065.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10408.xml | 未包含具体功能实现或为占位符。 |
| npc-loots/10365.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10271.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10266.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10009.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10036.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10217.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10219.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10130.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10433.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10245.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10006.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10081.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10082.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10207.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10206.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10434.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10426.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10039.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10190.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10324.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10299.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10386.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10062.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10191.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10268.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10235.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10084.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10292.xml                         | 定义和配置NPC的掉落物品集合，包括概率和ID。                          |
| npc-loots/10257.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10068.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10250.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10428.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10138.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10021.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10312.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10229.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10188.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10351.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10232.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10285.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10331.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10099.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10172.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10305.xml        | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                         |
| npc-loots/10357.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10395.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10034.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10136.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10017.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10353.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10224.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10180.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10243.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10150.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10011.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10085.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10104.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10424.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10372.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10315.xml          | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                          |
| npc-loots/10060.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10291.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10049.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10412.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10177.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10157.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10145.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10341.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10393.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10173.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10097.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10420.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10238.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10091.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10377.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10371.xml   | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。     |
| npc-loots/10413.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                                                    |
| npc-loots/10443.xml | 空文件                                                                                   |
| npc-loots/10373.xml | 定义了一个非玩家角色（NPC）的掉落物品列表，每个物品都具有一个掉落率。                                              |
| npc-loots/10432.xml | 空文件                                                                                   |
| npc-loots/10000.xml | 定义了一些NPC的掉落物品列表，每个物品都有一个掉率和物品ID。                                                     |
| npc-loots/10254.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。                                                    |
| npc-loots/10155.xml | 定义了一个NPC的掉落物品列表，每个物品都有一个掉落概率和物品ID。                                                  |
| npc-loots/10275.xml | 空文件                                                                                   |
| npc-loots/10051.xml | 定义了一个NPC的掉落物品列表，每个物品都有一个掉落概率和物品ID。                                                  |
| npc-loots/10102.xml | 定义了一个NPC的掉落物品列表，每个物品都有一个掉落概率和物品ID。                                                  |
| npc-loots/10295.xml | 储存了NPC的掉落物品信息，每个物品都有一个掉落概率和物品ID。                                                  |
| npc-loots/10128.xml | 定义了一个战利品列表，包含多个物品和物品的掉落概率。                                                       |
| npc-loots/10264.xml | 定义NPC的掉落物品规则和掉落概率。                                                                |
| npc-loots/10222.xml | 定义了一个npc的战利品配置文件，控制npc的掉落物品和掉落概率。                                                   |
| npc-loots/10003.xml | 定义了一些战利品物品，每个物品都有掉落概率和物品编号。                                                       |
| npc-loots/10383.xml | 空文件                                                                                   |
| npc-loots/10220.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10277.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10442.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10231.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10048.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10179.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10274.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10046.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10151.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10093.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10419.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/50002.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10187.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10329.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10284.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10327.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10197.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10059.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10194.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10344.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10320.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10115.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10055.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10117.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10107.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10345.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10441.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10018.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10035.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10390.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10019.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
| npc-loots/10193.xml | 定义和配置NPC的掉落战利品集合，包括掉落概率和物品ID。 |
|npc-loots/10159.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10340.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10270.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10100.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10230.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10304.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10262.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10369.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10075.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10162.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10043.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10092.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/50001.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10166.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10348.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
|npc-loots/10334.xml|定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID。|
| npc-loots/10252.xml | 定义和配置不同NPC的掉落战利品集合，包括掉落概率和物品ID          |
| npc-loots/10158.xml | 定义怪物掉落物品的概率和物品ID                                |
| npc-loots/10086.xml | 定义NPC的掉落物品的概率和物品ID                              |
| npc-loots/10067.xml | 配置游戏NPC的掉落物品信息                                      |
| npc-loots/10178.xml | 定义NPC的掉落物品集合                                         |
| npc-loots/10381.xml | 记录NPC掉落物品的信息                                         |
| npc-loots/10184.xml | 用于记录NPC掉落物品的空文件                                     |
| npc-loots/10244.xml | 定义NPC掉落物品的概率和物品编号                                |
| npc-loots/10195.xml | 定义NPC掉落物品的概率和物品编号                                |
| npc-loots/10430.xml | 定义NPC掉落物品的概率和标识符                                  |
| npc-loots/10133.xml | 定义战利品物品的掉落概率和标识符                                |
| npc-loots/10176.xml | 定义NPC掉落物品的空文件                                        |
| npc-loots/10248.xml | 空的掉落物品配置文件                                            |
| npc-loots/10239.xml | 定义具有相同掉落概率的两个掉落物品                               |
| npc-loots/10396.xml | 定义NPC掉落物品的概率和物品ID                                  |
| npc-loots/10020.xml | 定义战利品物品的信息                                           |
| npc-loots/40001.xml                     | 配置和定义40001 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10106.xml                     | 配置和定义10106 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10119.xml                     | 配置和定义10119 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10076.xml                     | 配置和定义10076 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10161.xml                     | 配置和定义10161 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10402.xml                     | 配置和定义10402 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10261.xml                     | 配置和定义10261 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10105.xml                     | 配置和定义10105 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10116.xml                     | 配置和定义10116 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10358.xml                     | 配置和定义10358 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10356.xml                     | 配置和定义10356 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10071.xml                     | 配置和定义10071 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10074.xml                     | 配置和定义10074 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10050.xml                     | 配置和定义10050 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10164.xml                     | 配置和定义10164 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10360.xml                     | 配置和定义10360 NPC的掉落战利品，包括掉落概率和物品ID。                                                                                                    |
| npc-loots/10014.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10249.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10387.xml           | 该文件为空，没有功能描述。                          |
| npc-loots/10267.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10233.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10211.xml           | 该文件为空，没有功能描述。                          |
| npc-loots/10040.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10279.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/49999.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10375.xml           | 该文件为空，没有功能描述。                          |
| npc-loots/10241.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10143.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10414.xml           | 该文件为空，没有功能描述。                          |
| npc-loots/10096.xml           | 该文件为空，没有功能描述。                          |
| npc-loots/10354.xml           | 定义和配置NPC的掉落战利品，包括掉落概率和物品ID。    |
| npc-loots/10411.xml           | 该文件为空，没有功能描述。                          |
| npc-loots/10200.xml | 定义和配置不同NPC的掉落战利品，包括掉落概率和物品ID。 |
| npc-loots/10183.xml | 未定义具体功能或用途，内容为空。 |
| npc-loots/10236.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10283.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10121.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10057.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10474.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10397.xml | 未定义具体功能或用途，内容为空。 |
| npc-loots/10167.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10203.xml | 未定义具体功能或用途，内容为空。 |
| npc-loots/10174.xml | 未定义具体功能或用途，内容为空。 |
| npc-loots/10389.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10298.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10406.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10309.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10140.xml | 定义NPC的物品掉落列表，包括掉落概率和物品ID。 |
| npc-loots/10073.xml      | 定义不同NPC的掉落战利品项目和对应的掉落概率、物品ID。           |
| npc-loots/10350.xml      | 定义NPC的战利品掉落数据，包括掉落物品和对应的概率。                  |
| npc-loots/10384.xml      | 无具体内容，可能为空的配置文件。                                       |
| npc-loots/10029.xml      | 定义NPC的战利品项目和对应的掉落概率，包含物品ID。                  |
| npc-loots/10347.xml      | 定义NPC的战利品掉落数据，包括掉落物品和对应的概率。                  |
| npc-loots/10031.xml      | 定义NPC的掉落物品和相应的掉落概率。                                       |
| npc-loots/10181.xml      | 无具体内容，可能为空的配置文件。                                       |
| npc-loots/10142.xml      | 定义NPC的掉落物品和对应的掉落概率。                                   |
| npc-loots/10129.xml      |  定义NPC的掉落物品和对应的掉落概率。                                     |
| npc-loots/10120.xml      |  定义NPC的掉落物品和对应的掉落概率。                                     |
| npc-loots/10337.xml      | 定义NPC的战利品掉落数据，包括掉落物品和对应的概率。                  |
| npc-loots/10366.xml      | 定义NPC的掉落物品和对应的掉落概率。                                   |
| npc-loots/10437.xml      | 无具体内容，可能为空的配置文件。                                       |
| npc-loots/10409.xml      | 无具体内容，可能为空的配置文件。                                       |
| npc-loots/10294.xml      | 定义不同物品的掉落概率信息。                                               |
| npc-loots/10202.xml      | 无具体内容，可能为空的配置文件。                                       |
| npc-loots/10113.xml | 定义和配置不同NPC的掉落战利品项目，包括掉落概率和物品ID |
| npc-loots/10123.xml | 描述游戏中NPC的掉落物品的概率和具体物品的编号 |
| npc-loots/10364.xml | 描述NPC的掉落物品列表，包括掉落概率和物品ID |
| npc-loots/10379.xml | 定义和配置不同NPC的掉落战利品项目，物品ID为5001，掉落概率为10 |
| npc-loots/10007.xml | 描述NPC的掉落物品列表，包括多个物品的掉落概率和物品编号 |
| npc-loots/10374.xml | 定义和配置不同NPC的掉落战利品项目，但在此文件中没有具体的物品信息 |
| npc-loots/10247.xml | 定义和配置不同NPC的掉落战利品项目，但在此文件中为空 |
| npc-loots/10435.xml | 描述NPC的掉落物品列表，包括一些物品的掉落概率和物品编号 |
| npc-loots/10170.xml | 定义和配置不同NPC的掉落战利品项目，但在此文件中为空 |
| npc-loots/40004.xml | 描述NPC的掉落物品列表，但在此文件中为空 |
| npc-loots/10037.xml | 描述NPC的掉落物品列表，具有各物品的掉落概率和物品编号 |
| npc-loots/10342.xml | 描述NPC的掉落物品列表，具有各物品的掉落概率和物品编号 |
| npc-loots/10336.xml | 描述NPC的掉落物品列表，具有各物品的掉落概率和物品编号 |
| npc-loots/10258.xml | 描述NPC的掉落物品列表，具有各物品的掉落概率和物品编号 |
| npc-loots/10218.xml | 定义和配置不同NPC的掉落战利品项目，但在此文件中为空 |
| npc-loots/10323.xml | 描述NPC的掉落物品列表，具有各物品的掉落概率和物品编号 |
| npc-loots/50003.xml   | 定义和配置不同NPC的掉落战利品项目          |
| npc-loots/10163.xml   | 未确定功能（空文件）                     |
| npc-loots/10307.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10410.xml   | 空文件                                  |
| npc-loots/10273.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10024.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10290.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10152.xml   | 空文件                                  |
| npc-loots/10216.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10186.xml   | 空文件                                  |
| npc-loots/10417.xml   | 空文件                                  |
| npc-loots/10317.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10440.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10208.xml   | 空文件                                  |
| npc-loots/10063.xml   | 定义了NPC掉落物品及其掉落概率              |
| npc-loots/10171.xml   | 未确定功能（空文件）                     |
| npc-loots/10416.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10135.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10319.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10349.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10131.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10201.xml           | 此文件中没有具体的代码逻辑      |
| npc-loots/10382.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10002.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10047.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10376.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/40005.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10095.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10032.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10362.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10125.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10359.xml           | 定义和配置NPC的掉落物品列表     |
| npc-loots/10122.xml | 定义和配置不同NPC的掉落战利品，包括概率和物品ID                     |
| npc-loots/10154.xml | 设置NPC角色的掉落物品和概率                                   |
| npc-loots/10058.xml | 描述NPC战斗中可能掉落的物品和概率                           |
| npc-loots/10153.xml | 定义怪物NPC在击败后可能掉落的物品及概率                       |
| npc-loots/10226.xml | 定义一组掉落物品及其概率                                   |
| npc-loots/10094.xml | 无功能，空文件                                         |
| npc-loots/10418.xml | 定义一组掉落物品，但没有具体内容                             |
| npc-loots/10234.xml | 描述NPC战斗中可能掉落的物品及其概率                           |
| npc-loots/10001.xml | 定义一组掉落物品及其概率                                   |
| npc-loots/10388.xml | 无功能，空文件                                         |
| npc-loots/10010.xml | 描述NPC战斗中可能掉落的物品及其概率                           |
| npc-loots/10213.xml | 无功能，空文件                                         |
| npc-loots/10141.xml | 定义一组掉落物品及其概率                                   |
| npc-loots/10077.xml | 定义NPC掉落物品及其概率                                   |
| npc-loots/10422.xml | 定义一组战利品的掉落概率和物品代码                             |
| npc-loots/10237.xml | 描述一组战利品物品及其掉落概率                               |
| npc-loots/10069.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10124.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10005.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10398.xml | 空文件，无具体功能。 |
| npc-loots/10112.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10126.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10322.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10025.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10363.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10160.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10156.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10223.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10255.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10196.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10212.xml | 空文件，无具体功能。 |
| npc-loots/10165.xml | 定义和配置NPC战斗中的战利品掉落概率和物品ID。 |
| npc-loots/10016.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10044.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10308.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10137.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10289.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10205.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10287.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10423.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10004.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10227.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10041.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10378.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10134.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10066.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10306.xml | 定义空的NPC战利品掉落信息。 |
| npc-loots/10407.xml | 定义和配置NPC战斗中可能掉落的战利品，包括掉落概率和物品ID。 |
| npc-loots/10169.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10189.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10221.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10127.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10391.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10272.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10070.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10103.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10080.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10148.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10052.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10087.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10013.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10296.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10214.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10276.xml             | 定义和配置NPC战斗中可能掉落的战利品              |
| npc-loots/10038.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10101.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10439.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10314.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10030.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10326.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10168.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10079.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10192.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10053.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10325.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10400.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10355.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10054.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10061.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10431.xml     | 配置NPC战斗中可能掉落的战利品                      |
| npc-loots/10027.xml     | 配置NPC战斗中可能掉落的战利品                      |




### Quests

| 文件路径                              | 功能描述                             |
| --------------------------------------- | --------------------------------------------------------- |
| Quests/12.lua        | 定义任务条件、奖励和步骤函数以及任务进度检查和管理。       |
| Quests/28.lua        | 控制一个游戏任务系统，包括任务开始、完成、取消和进度检查。 |
| Quests/479.lua       | 实现任务开始、完成、验证以及任务进度检查的相关操作。       |
| Quests/281.lua       | 管理一个任务系统，验证条件、开始、完成、取消和检查任务进度。 |
| Quests/170.lua       | 定义任务的属性，如任务ID、等级要求、奖励和相关函数。         |
| Quests/46.lua        | 控制任务的开始、完成和取消，以及检查任务进行的步骤。       |
| Quests/298.lua       | 实现任务系统，包含任务开始、完成、取消和检查任务进度。     |
| Quests/404.lua       | 实现任务的验证、开始、完成和取消，以及任务进度的检查。       |
| Quests/245.lua       | 设计和实现任务系统，包括任务开始、完成、取消和检查进度。     |
| Quests/297.lua       | 包含任务的开始、完成、取消和检查任务进度等相关函数。         |
| Quests/420.lua       | 实现任务开始、完成、取消和奖励发放，包括步骤和条件的实现。   |
| Quests/240.lua       | 任务系统的设计和实现，包括任务开始、完成、取消和检查进度。   |
| Quests/156.lua       | 实现任务的开始、完成、取消和检查任务进度的相关操作。       |
| Quests/370.lua       | 设计和管理任务系统，包括开始、完成、取消和检查任务进度。     |
| Quests/309.lua       | 任务系统的设计和实现，包括任务的开始、完成、取消和进度检查。 |
| Quests/274.lua       | 定义和管理游戏任务，包括开始、完成、取消和进度检查等操作。   |
| Quests/317.lua | 游戏任务系统中的脚本，实现任务的管理、验证、开始、完成和进度检查等功能。|
| Quests/383.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/201.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/226.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/333.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/248.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/377.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/335.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/253.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/391.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/233.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/4.lua   | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/159.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/174.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/438.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/422.lua | 游戏任务系统中的脚本，定义了一个任务的属性和相关函数，包括任务的验证、开始、完成和步骤逻辑处理等。|
| Quests/47.lua    | 实现游戏任务系统的相关功能，包括任务管理、验证、开始、完成和进度检查。                                              |
| Quests/8.lua     | 实现游戏任务系统的脚本，包含任务的参数定义、验证、开始和完成等功能。                                                   |
| Quests/469.lua   | 实现游戏任务系统的脚本，定义了任务的属性和操作函数，包括任务验证、开始、完成、取消和进度检查等功能。                             |
| Quests/284.lua   | 游戏任务系统的脚本文件，定义了任务属性、奖励以及验证、开始、完成和检查进度等功能。                                             |
| Quests/396.lua   | 游戏任务系统的脚本文件，用于实现任务的验证、开始、完成和进度检查等功能，同时定义了任务的相关属性和奖励。                             |
| Quests/472.lua   | 游戏任务系统的脚本文件，定义了任务的ID、要求、奖励以及任务的验证、开始、完成和取消等操作。                                         |
| Quests/280.lua   | 游戏任务系统的脚本文件，定义了特定任务的属性和相关函数，包括任务验证、开始、完成和检查进度等功能。                                   |
| Quests/416.lua   | 游戏任务系统的脚本文件，用于实现任务的验证、开始、完成、取消和进度检查等功能，包括特定任务的属性和与任务相关的操作函数。                       |
| Quests/400.lua   | 游戏任务系统的脚本文件，定义了一个具体任务的相关操作，包括任务验证、开始、完成、取消和进度检查等功能，并给予玩家相应的奖励。                    |
| Quests/150.lua   | 游戏任务系统的脚本文件，用于实现任务的验证、开始、完成和进度检查等功能，定义了任务的ID、要求、奖励等属性。                             |
| Quests/352.lua   | 游戏任务系统的脚本文件，包含了任务的验证、开始、完成和取消等功能的实现，以及对任务进度的检查和处理。                                   |
| Quests/137.lua   | 游戏任务系统的脚本文件，定义了任务的属性和相关操作函数，实现了任务验证、开始、完成和进度检查等功能的处理。                              |
| Quests/16.lua    | 游戏任务系统的脚本文件，定义了任务的属性和相关操作函数，包括任务的开始、完成、取消等功能，以及针对特定步骤的处理函数。                        |
| Quests/211.lua   | 游戏任务系统的脚本文件，定义了一个任务的属性和操作函数，包括任务的验证、开始、完成、取消以及任务步骤的处理等。                             |
| Quests/173.lua   | 游戏任务系统的脚本文件，实现了一个具体任务的逻辑，包括任务的开始、完成、取消和验证等功能，还定义了任务的奖励和步骤处理函数。                       |
| Quests/345.lua   | 游戏任务系统的脚本文件，实现了一个任务的开始、完成和验证等功能，包含任务ID、等级要求和奖励等属性。                                     |
| Quests/218.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/289.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/209.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/144.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/287.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/257.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/348.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/227.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/366.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/411.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/225.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/361.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/501.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/431.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/200.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/272.lua                 | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本 |
| Quests/444.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/457.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/336.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/351.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/306.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/206.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/480.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/151.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/484.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/390.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/453.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/447.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/259.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/199.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/176.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/217.lua        | 游戏任务系统脚本，实现任务的管理、验证、开始、完成和进度检查等功能 |
| Quests/124.lua              | 实现游戏任务管理、验证、开始、完成和进度检查等功能的脚本。 |
| Quests/5.lua                | 定义游戏任务的逻辑流程和奖励，并包含任务的开始、完成和取消函数。   |
| Quests/482.lua              | 实现游戏任务的管理、验证、开始、完成和进度检查等功能的脚本。 |
| Quests/429.lua              | 实现游戏任务的开始、完成、取消和进度检查等功能的脚本。      |
| Quests/285.lua              | 实现游戏任务的逻辑流程和步骤函数，并包含开始、完成和取消函数。   |
| Quests/322.lua              | 描述游戏任务的属性和行为，并包含任务的开始、完成、取消和进度验证等函数。 |
| Quests/468.lua              | 定义游戏任务的各种属性和行为，包括任务验证、开始、完成和进度检查。  |
| Quests/279.lua              | 实现游戏任务的各种操作和进度检查功能，并定义了开始、完成和取消函数。   |
| Quests/442.lua              | 定义游戏任务的ID、等级要求、奖励和相关函数，包括开始、完成和进度检查。 |
| Quests/315.lua              | 包含任务的ID、等级要求、奖励和逻辑，以及任务开始、完成和取消函数。    |
| Quests/487.lua              | 一个任务脚本，定义了任务的ID、属性和行为，包含任务的开始、完成、取消和进度检查等函数。 |
| Quests/500.lua              | 描述任务的属性、奖励和行为逻辑，并定义了任务的开始、完成、取消和进度检查函数。 |
| Quests/237.lua              | 描述任务的属性、奖励和行为逻辑，并定义了任务的开始、完成和进度检查函数。   |
| Quests/452.lua              | 定义任务的属性和行为，并包含开始、完成、取消和检查任务进度的函数。    |
| Quests/29.lua               | 包含任务的ID、要求和奖励等属性，以及用于验证、开始、完成和取消任务的函数。 |
| Quests/36.lua               | 定义了一个任务的属性和行为，其中包括任务的开始、结束、取消和检查步骤等函数。  |
| Quests/39.lua            | 实现游戏任务系统的脚本，管理、验证、开始、完成和进度检查等任务功能。 |
| Quests/180.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/198.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/175.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/23.lua            | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/312.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/342.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/126.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/360.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/17.lua            | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/319.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/42.lua            | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/436.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/499.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/158.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/140.lua           | 实现游戏任务系统的脚本，定义任务的属性、奖励和步骤等信息。       |
| Quests/407.lua     | 实现游戏任务系统的管理、验证、开始、完成和进度检查等功能。           |
| Quests/282.lua     | 定义任务的基本信息，包括任务ID、要求的角色等级、奖励、任务步骤等。实现相关任务功能函数。 |
| Quests/163.lua     | 定义任务步骤和完成条件，任务包括获取信件和交付信件两个步骤。给予玩家一定奖励。 |
| Quests/441.lua     | 定义任务ID和任务的基本要求，包括等级、奖励等。实现相关任务功能函数。    |
| Quests/191.lua     | 定义任务步骤，需要与NPC交谈并交付信件。给予玩家一定奖励。             |
| Quests/132.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/385.lua     | 定义任务的基本属性，包括奖励物品、货币和经验。提供任务的验证、开始、完成和取消函数。 |
| Quests/334.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/252.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/405.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/275.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/207.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/31.lua      | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/203.lua     | 定义任务的基本属性和处理函数，实现多个任务步骤的逻辑，并给予相关的奖励。   |
| Quests/401.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/288.lua     | 定义任务的基本属性和处理函数，未提供具体的任务逻辑。                  |
| Quests/395.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/183.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/459.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/278.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/299.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/241.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/462.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/467.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/32.lua                     | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/314.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/246.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/223.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/222.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/430.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/488.lua                    | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/30.lua                     | 管理、验证、开始、完成和进度检查游戏任务系统功能 |
| Quests/466.lua | 任务文件，实现游戏任务管理和验证功能。 |
| Quests/202.lua | 游戏任务文件，定义任务要求、奖励和步骤。 |
| Quests/290.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/483.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/368.lua | 游戏任务文件，定义一系列任务要求和奖励。 |
| Quests/38.lua | 游戏任务文件，定义任务的要求、奖励和步骤，玩家需完成对话和收集任务物品。 |
| Quests/243.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/213.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/145.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/19.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/271.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/231.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/220.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/250.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/178.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/406.lua | 游戏任务文件，定义任务要求、奖励和步骤，包含任务验证、开始、完成和检查。 |
| Quests/127.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/24.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/249.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/450.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/341.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/446.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/434.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/398.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/456.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/26.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/247.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/443.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/477.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/2.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/359.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/136.lua | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等 |
| Quests/437.lua           | 实现游戏任务系统核心功能，包括任务管理、验证、开始、完成和进度检查等。 |
| Quests/307.lua           | 实现特定任务的验证、开始、完成和进度检查，包括任务的等级要求和奖励设定。 |
| Quests/346.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/338.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/239.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/13.lua            | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/215.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/363.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/141.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/464.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/415.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/470.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/258.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/320.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/129.lua           | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/3.lua             | 定义特定任务的要求和奖励，实现任务的验证、开始、完成、进度检查等功能。 |
| Quests/143.lua | 实现游戏任务系统核心功能，包括任务管理、验证、开始、完成和进度检查等。|
| Quests/139.lua | 实现一个任务，包含任务属性定义和相关函数，如验证、开始、完成和进度检查。|
| Quests/318.lua | 处理任务相关的逻辑，定义任务属性、验证、开始、完成和取消任务的函数等。|
| Quests/269.lua | 定义任务属性和相关函数，处理任务状态和进度的检查和更新。|
| Quests/146.lua | 实现任务的初始化、验证、完成和取消等功能，包括与NPC对话和物品交换的逻辑。|
| Quests/424.lua | 处理任务相关的逻辑，如验证、开始、完成和取消任务，以及检查任务进度。|
| Quests/455.lua | 处理一个任务的逻辑，包括验证、开始、完成和取消任务，以及检查任务进度。|
| Quests/337.lua | 处理任务相关的逻辑，定义任务属性和相关函数，如验证、开始、完成和检查任务进度。|
| Quests/476.lua | 实现一个任务脚本，包含任务属性定义和相关函数，如验证、开始、完成和检查任务进度。|
| Quests/303.lua | 处理一个任务的逻辑，包括任务属性定义、验证、开始、完成和检查任务进度等。|
| Quests/386.lua | 处理任务相关的逻辑，定义任务属性、验证、开始、完成和检查任务进度等函数。|
| Quests/489.lua | 实现游戏中的任务功能，定义任务属性和相关函数，如验证、开始、完成和检查任务进度。|
| Quests/228.lua | 任务脚本，定义任务属性和相关函数，如验证、开始、完成和检查任务进度。|
| Quests/357.lua | 处理游戏中任务的逻辑，如验证、开始、结束、取消和检查进展等。|
| Quests/194.lua | 实现游戏中的任务功能，包括任务属性定义、验证、开始、完成和检查任务进度等。|
| Quests/283.lua | 游戏任务脚本，定义任务属性、验证、开始、完成和检查任务进度等函数。|
| Quests/166.lua   | 实现游戏任务系统的核心功能，包括任务管理、验证、开始、完成和进度检查等。 |
| Quests/413.lua   | 实现一个具体的任务，包括任务的开始、验证、完成和取消等功能。 |
| Quests/497.lua   | 实现一个要求玩家达到指定等级的任务，完成后给予奖励。            |
| Quests/210.lua   | 实现一个任务的整体流程控制，包括开始、完成、取消和检查任务进度等功能。 |
| Quests/133.lua   | 实现一个任务的具体步骤和触发条件，完成后给予奖励。           |
| Quests/367.lua   | 实现一个任务脚本，包括任务的开始、完成、取消和验证等功能。     |
| Quests/268.lua   | 实现一个任务游戏的逻辑，包括验证、开始、完成和检查任务等操作。  |
| Quests/495.lua   | 实现一个特定等级要求的任务，完成后给予奖励并触发下一个任务。      |
| Quests/277.lua   | 实现一个游戏任务的功能，包括验证、开始、完成和取消任务等操作。 |
| Quests/130.lua   | 实现一个游戏任务的功能，包括验证、开始、完成和奖励等操作。      |
| Quests/382.lua   | 实现一个任务的功能，包括验证、开始、完成和检查任务进度等操作。  |
| Quests/197.lua   | 实现一个任务的起始和完成步骤，触发其他任务的起始步骤。            |
| Quests/432.lua   | 实现一个游戏任务的逻辑，包括验证、开始、完成和检查任务进度等操作。 |
| Quests/349.lua   | 实现一个任务的功能，包括验证、开始、完成和检查任务进度等操作。  |
| Quests/147.lua   | 实现一个任务的功能，包括验证、开始、完成和奖励等操作。         |
| Quests/295.lua   | 实现一个任务的功能，包括开始、完成、取消和验证任务等操作。      |
| Quests/316.lua | 实现游戏任务管理、验证、开始、完成和进度检查的核心功能 |
| Quests/216.lua | 定义一个任务，包括要求等级、下一个任务和奖励等内容 |
| Quests/330.lua | 实现任务的开始、完成、取消和进度检查操作 |
| Quests/291.lua | 实现游戏任务的逻辑和功能 |
| Quests/451.lua | 定义一个任务，包括要求等级、下一个任务和奖励等内容 |
| Quests/355.lua | 实现游戏任务的逻辑和功能 |
| Quests/264.lua | 定义一个任务，包括要求等级、下一个任务和奖励等内容 |
| Quests/418.lua | 控制游戏任务的开始、结束、取消和检查进度等操作 |
| Quests/449.lua | 定义一个任务，包括要求等级、下一个任务和奖励等内容 |
| Quests/410.lua | 实现游戏任务的逻辑和功能 |
| Quests/380.lua | 管理任务相关的逻辑，包括任务开始、完成、取消和检查进度等操作 |
| Quests/270.lua | 实现游戏任务的逻辑和功能 |
| Quests/388.lua | 实现任务的开始、进行和完成的各个阶段 |
| Quests/15.lua | 实现任务的验证、开始、完成和取消等功能 |
| Quests/302.lua | 处理游戏任务相关功能，包括验证、开始、完成、取消及进度检查等操作 |
| Quests/149.lua | 定义一个任务，包括等级要求、奖励和相关操作函数 |
| Quests/347.lua   | 实现游戏任务系统的核心逻辑和功能，包括任务管理、验证、开始、完成、取消和进度检查等操作。 |
| Quests/242.lua   | 定义具体任务的需求、奖励和步骤，包含验证、开始、完成和取消任务的函数。    |
| Quests/160.lua   | 实现有关任务的功能，包含任务的属性、验证、开始、完成和检查进度的函数。   |
| Quests/311.lua   | 定义一个特定任务的需求、奖励和处理函数，包括验证、开始、结束和检查任务进度的功能。 |
| Quests/169.lua   | 包含任务的属性和处理函数，实现任务的开始、完成、取消以及进度检查等功能。 |
| Quests/292.lua   | 实现特定任务的需求、奖励和处理函数，包括验证、开始、结束和检查任务进度的功能。 |
| Quests/439.lua   | 管理任务的开始、结束、取消以及验证，并定义了任务的要求、奖励和进度检查函数。 |
| Quests/261.lua   | 实现特定任务的开始、完成、取消和进度检查功能，定义了任务的相关属性和处理函数。 |
| Quests/402.lua   | 任务处理脚本，包含开始、完成、取消以及进度检查等函数，并定义了任务的要求和奖励。  |
| Quests/465.lua   | 实现特定任务的开始、完成、取消和进度检查功能，定义了任务的相关属性和处理函数。 |
| Quests/251.lua   | 定义任务的要求、奖励、步骤和进度检查函数，包含任务开始、完成和取消的处理。   |
| Quests/350.lua   | 管理任务的开始、完成、取消和验证等功能，并定义了任务的需求、奖励和进度检查函数。 |
| Quests/212.lua   | 任务脚本文件，定义了任务开始、完成、取消和验证的函数，以及任务相关的变量。      |
| Quests/276.lua   | 实现特定任务的开始、完成、取消和进度检查功能，定义了任务的相关属性和处理函数。 |
| Quests/161.lua   | 定义任务的属性、开始、结束、取消和进度检查等函数，控制任务的流程和奖励。       |
| Quests/260.lua   | 实现特定任务的开始、完成、取消和进度检查功能，定义了任务的相关属性和处理函数。 |
| Quests/474.lua  | 实现游戏任务系统的管理、验证、开始、完成和进度检查等操作。|
| Quests/128.lua  | 处理特定任务的逻辑和奖励。                                    |
| Quests/494.lua  | 实现游戏任务的逻辑和检查进度等操作。                        |
| Quests/167.lua  | 实现一个游戏任务，包含任务属性定义和任务操作函数。          |
| Quests/339.lua  | 实现任务验证、开始、完成、取消和进度检查等操作。              |
| Quests/296.lua  | 实现游戏任务的逻辑和奖励。                                    |
| Quests/193.lua  | 处理一个任务的逻辑和奖励。                                    |
| Quests/498.lua  | 实现一个游戏中特定任务的逻辑和奖励。                          |
| Quests/369.lua  | 实现游戏任务的逻辑和奖励。                                    |
| Quests/485.lua  | 定义一个任务的相关数据，包括任务ID、要求、奖励等。            |
| Quests/308.lua  | 实现游戏任务的逻辑和奖励。                                    |
| Quests/365.lua  | 处理一个任务的逻辑和奖励。                                    |
| Quests/326.lua  | 处理游戏任务的逻辑，包括任务要求、奖励和任务操作。            |
| Quests/362.lua  | 实现游戏任务的逻辑和奖励。                                    |
| Quests/165.lua  | 处理游戏任务的相关逻辑和奖励。                                |
| Quests/325.lua  | 管理游戏任务的相关逻辑和操作。                                |
| Quests/157.lua   | 实现游戏任务系统中某项具体任务的逻辑处理            |
| Quests/224.lua   | 定义一个任务以及任务开始、完成、取消和任务步骤处理的函数 |
| Quests/266.lua   | 控制一个特定任务的逻辑和奖励                      |
| Quests/321.lua   | 实现游戏任务系统中任务的管理、验证、开始、完成、取消和进度检查等操作 |
| Quests/344.lua   | 定义一个任务以及任务开始、完成、取消和任务步骤处理的函数 |
| Quests/427.lua   | 定义一个任务以及任务开始、完成、取消和任务步骤处理的函数 |
| Quests/463.lua   | 控制一个任务的逻辑和奖励                          |
| Quests/327.lua   | 控制一个任务的逻辑和奖励                          |
| Quests/409.lua   | 实现游戏任务系统中的具体任务逻辑处理                 |
| Quests/408.lua   | 控制一个任务的逻辑和奖励                          |
| Quests/387.lua   | 控制一个任务的逻辑和奖励                          |
| Quests/419.lua   | 定义一个任务以及任务开始、完成、取消和任务步骤处理的函数 |
| Quests/134.lua   | 实现游戏任务系统中某项具体任务的逻辑处理            |
| Quests/496.lua   | 定义一个任务以及任务开始、完成、取消和任务步骤处理的函数 |
| Quests/22.lua    | 定义一个任务以及任务开始、完成、取消和任务步骤处理的函数 |
| Quests/354.lua   | 控制一个任务的逻辑和奖励                          |
| Quests/229.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/286.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/475.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/293.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/374.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/44.lua    | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/323.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/343.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/204.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/135.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/267.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/262.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/196.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/181.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/445.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/244.lua   | 实现游戏任务的定义、管理和处理，包括任务的开始、完成、取消和进度检查等操作。 |
| Quests/491.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/221.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/397.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/425.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/414.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/304.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/358.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/172.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/162.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/254.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/381.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/305.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/403.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/392.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/232.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/394.lua | 实现游戏任务系统的任务定义、管理和处理 |
| Quests/256.lua               | 实现游戏任务系统中任务256的定义和处理。          |
| Quests/454.lua               | 实现游戏任务系统中任务454的定义和处理。          |
| Quests/123.lua               | 实现游戏任务系统中任务123的定义和处理。          |
| Quests/473.lua               | 实现游戏任务系统中任务473的定义和处理。          |
| Quests/399.lua               | 实现游戏任务系统中任务399的定义和处理。          |
| Quests/294.lua               | 实现游戏任务系统中任务294的定义和处理。          |
| Quests/461.lua               | 实现游戏任务系统中任务461的定义和处理。          |
| Quests/25.lua                | 实现游戏任务系统中任务25的定义和处理。           |
| Quests/164.lua               | 实现游戏任务系统中任务164的定义和处理。          |
| Quests/34.lua                | 实现游戏任务系统中任务34的定义和处理。           |
| Quests/376.lua               | 实现游戏任务系统中任务376的定义和处理。          |
| Quests/440.lua               | 实现游戏任务系统中任务440的定义和处理。          |
| Quests/9.lua                 | 实现游戏任务系统中任务9的定义和处理。            |
| Quests/458.lua               | 实现游戏任务系统中任务458的定义和处理。          |
| Quests/412.lua               | 实现游戏任务系统中任务412的定义和处理。          |
| Quests/265.lua               | 实现游戏任务系统中任务265的定义和处理。          |
| Quests/310.lua        | 实现游戏任务系统，包括任务的定义、管理和处理，以及任务的开始、完成、取消和进度检查等操作。 |
| Quests/273.lua        | 实现游戏任务系统的一部分，定义了任务的属性和相关函数。       |
| Quests/435.lua        | 任务的逻辑脚本，包括任务的开始、结束、验证和取消等函数。     |
| Quests/331.lua        | 描述任务的属性、奖励和相关函数，还包括任务验证和进度检查的功能。 |
| Quests/236.lua        | 任务脚本，定义了任务的属性、步骤和相关函数。                 |
| Quests/421.lua        | 处理游戏任务的Lua脚本，定义了任务属性和处理函数。             |
| Quests/168.lua        | 任务脚本，定义一个指定ID的任务及其相关函数和步骤。           |
| Quests/27.lua         | 实现游戏任务系统的一部分，包括任务验证、开始、完成和检查进度的函数。 |
| Quests/353.lua        | 包含任务属性和相关函数的Lua脚本文件。                         |
| Quests/20.lua         | 处理任务的Lua脚本，包括任务的属性、奖励和步骤处理的函数。     |
| Quests/40.lua         | 实现任务的逻辑脚本，包含任务的属性、奖励和相关函数。         |
| Quests/182.lua        | 实现任务系统的一部分，定义了任务ID、奖励和检查进度的函数。   |
| Quests/138.lua        | 处理游戏任务的Lua脚本文件，定义了任务属性和相关函数。         |
| Quests/433.lua        | 任务脚本，定义了任务属性和处理函数，使用Saga库来给予玩家奖励。 |
| Quests/481.lua        | 实现任务系统的一部分，定义了任务属性、奖励和检查进度的函数。 |
| Quests/493.lua        | 任务脚本，定义了任务属性、奖励和任务进度检查的函数。         |
| Quests/448.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/375.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/238.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/379.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/328.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/14.lua                 | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/417.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/389.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/356.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/478.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/35.lua                 | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/230.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/1.lua                  | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/11.lua                 | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/255.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/205.lua                | 实现游戏任务系统，包括任务定义、管理和处理，任务开始、完成、取消和进度检查等操作。 |
| Quests/384.lua         | 游戏任务系统中任务的定义、管理、处理和相关操作       |
| Quests/6.lua           | 游戏任务的定义、验证、开始、完成和取消              |
| Quests/263.lua         | 游戏任务的定义、验证、开始、完成和取消，带有多个步骤 |
| Quests/378.lua         | 游戏任务的定义、验证、开始、完成和取消              |
| Quests/332.lua         | 游戏任务的定义、验证、开始、完成和检查              |
| Quests/486.lua         | 游戏任务的定义、验证、开始、完成和相关操作          |
| Quests/426.lua         | 游戏任务的定义、验证、开始、完成和任务步骤处理      |
| Quests/471.lua         | 游戏任务的定义、验证、开始、完成和任务进度检查      |
| Quests/428.lua         | 游戏任务的定义、验证、开始、完成和任务步骤处理      |
| Quests/142.lua         | 游戏任务的定义、验证、开始、完成和任务进度处理      |
| Quests/234.lua         | 游戏任务的定义、验证、开始、完成和任务步骤处理      |
| Quests/423.lua         | 游戏任务的定义、验证、开始、完成和任务进度检查      |
| Quests/208.lua         | 游戏任务的定义、验证、开始、完成和任务进度处理      |
| Quests/171.lua         | 游戏任务的定义、验证、开始、完成和任务进度检查      |
| Quests/460.lua         | 游戏任务的定义、验证、开始、完成和任务进度处理      |
| Quests/148.lua         | 游戏任务的定义、验证、开始、完成和任务进度检查      |
| Quests/313.lua | 实现游戏任务系统中任务的定义、验证、开始、完成、取消和进度检查等功能。  |
| Quests/492.lua | 实现游戏任务系统中包含多个步骤的任务的功能。                     |
| Quests/125.lua | 实现游戏任务系统中任务的开始、验证、取消、完成和进度检查等操作。    |
| Quests/195.lua | 实现游戏任务系统中任务进展和奖励的定义及相关处理函数。            |
| Quests/235.lua | 实现游戏任务系统中任务的开始、验证、完成、取消和进度检查等功能。    |
| Quests/10.lua  | 实现游戏任务系统中任务的开始、完成、取消和进度检查等基本功能。      |
| Quests/177.lua | 实现游戏任务系统中具有多个步骤和相应任务完成条件的任务。             |
| Quests/219.lua | 实现游戏中具有多个步骤和相应任务完成条件的任务，并提供任务开始、完成、取消和进度检查等功能。 |
| Quests/214.lua | 实现游戏任务系统中任务的开始、完成、取消和检查进度等功能。            |
| Quests/393.lua | 实现游戏任务系统中通过Saga函数库管理任务进展和NPC交互的功能。          |
| Quests/300.lua | 实现游戏任务系统中任务的验证、开始、完成、取消和进度检查等操作。       |
| Quests/131.lua | 实现游戏任务系统中包含多个步骤和相应任务完成条件的任务。              |
| Quests/192.lua | 实现游戏任务系统中包含多个步骤和相应任务完成条件的任务。              |



### Saga.Map

| 文件路径                                               | 文件功能                                                     |
| ------------------------------------------------------ | ------------------------------------------------------------ |
| Saga.Map/CodeAnalysis.xml          | 存储项目中使用的单词和缩写的定义的XML格式字典文件                    |
| Saga.Map/ndoc.xml                  | 配置文档生成器以生成各种类型的文档，如帮助文件、API文档等的XML文件     |
| Saga.Map/Saga.Map.csproj           | C#项目文件，用于构建项目，包含配置文件、编译文件和引用的外部程序集    |
| Saga.Map/App.config                | 应用程序的运行环境配置文件，定义了各种功能模块的相关配置              |
| Saga.Map/Properties/SagaMap.sdm    | 用于描述项目中的系统定义的System Definition Model (SDM)文件          |
| Saga.Map/DelimitedReader.cs        | 定义了一个用于读取分隔符文件的C#类                              |
| Saga.Map/Program.cs                | 包含入口点Main方法和初始化配置、加载操作的C#程序文件                |
|--------|---------|
| Saga.Map/Properties/AssemblyInfo.cs                      | 包含程序集的基本信息和权限设置                      |
|--------|---------|
| Saga.Map/PrimaryTypes/Addition.cs  | 定义了一个C#类，用于处理加法运算和加法状态                        |
| Saga.Map/PrimaryTypes/MapItem.cs   | 定义了一个C#类，表示地图中的物品对象                              |
| Saga.Map/PrimaryTypes/Zone.cs      | 定义了一个C#类，表示地图中的区域对象                              |
| Saga.Map/PrimaryTypes/Monster.cs   | 定义了一个C#类，表示游戏中的怪物角色                              |
| Saga.Map/PrimaryTypes/Character.cs | 定义了一个C#类，表示游戏中的角色对象                              |
| Saga.Map/PrimaryTypes/Rag2Item.cs  | 定义了一个C#类，表示游戏中的道具物品对象                            |
| Saga.Map/PrimaryTypes/Weapon.cs    | 定义了一个C#类，表示游戏中的武器对象                                |
| Saga.Map/PrimaryTypes/Tempalte.BaseNpc.cs | 定义了一个C#抽象类，作为基类用于表示游戏中的NPC角色                      |
| Saga.Map/PrimaryTypes/BaseMob.cs   | 定义了一个C#抽象类，作为基类用于表示游戏中的怪物角色                    |
| Saga.Map/PrimaryTypes/LootCollection.cs | 实现物品的拾取功能                                           |
| Saga.Map/PrimaryTypes/Actor.cs          | 定义角色对象及其属性和方法                                   |
| Saga.Map/PrimaryTypes/MapObject.cs      | 定义地图对象的基本属性和方法                                 |
| Saga.Map/PrimaryTypes/Regiontree.cs     | 实现管理地图区域的树结构                                     |
| Saga.Map/PrimaryTypes/BattleStatus.cs   | 处理战斗状态及相关属性和方法                                 |
|--------|---------|
| Saga.Map/World Tasks/Tasks.Corpses.cs   | 处理清理尸体的任务                                           |
| Saga.Map/World Tasks/Tasks.WorldTime.cs | 处理世界时间的更新和管理                                     |
| Saga.Map/World Tasks/Tasks.Respawn.cs   | 处理角色复活相关的任务                                       |
| Saga.Map/World Tasks/Tasks.AI.cs        | 实现生命周期AI的订阅和取消订阅                                 |
| Saga.Map/World Tasks/Tasks.Battlethread.cs | 实现任务处理的线程池                                         |
| Saga.Map/World Tasks/Tasks.Shipservice.cs | 处理船只服务相关的任务                                       |
| Saga.Map/World Tasks/Tasks.Lifecycle.cs | 处理角色生命周期的管理                                       |
| Saga.Map/World Tasks/Tasks.MailService.cs | 处理邮件服务相关的任务                                       |
| Saga.Map/World Tasks/Tasks.Maintaince.cs | 处理维护任务相关的检查和处理                                 |
| Saga.Map/World Tasks/Tasks.RefreshNpc.cs | 处理NPC刷新任务                                               |
| Saga.Map/World Tasks/Tasks.DynamicWeather.cs | 处理动态天气情况的刷新任务                                   |
|--------|---------|
| Saga.Map/Tables/Table ScenarioQuest/ScenarioQuest.QuestComplete.cs | 处理任务的完成和任务奖励                                                                           |
| Saga.Map/Tables/Table ScenarioQuest/ScenarioQuest.StepComplete.cs | 处理任务的步骤完成                                                                               |
| Saga.Map/Tables/Table ScenarioQuest/ScenarioQuest.InsertQuest.cs | 将新任务插入到任务列表中                                                                         |
| Saga.Map/Tables/Table ScenarioQuest/ScenarioQuest.StartEvent.cs | 处理任务开始时的事件                                                                             |
| Saga.Map/Tables/Table ScenarioQuest/ScenarioQuest.CurrentStep.cs | 获取当前任务的步骤                                                                               |
| Saga.Map/Tables/Table ScenarioQuest/ScenarioQuest.AddStep.cs | 添加新的任务步骤                                                                                 |
| Saga.Map/Tables/Table Quest/Quest.NpcGiveItem.cs               | 处理NPC给予角色物品的操作                                                                          |
| Saga.Map/Tables/Table Quest/Quest.LastDialog.cs               | 获取最后一个对话的对话ID                                                                          |
| Saga.Map/Tables/Table Quest/Quest.GiveZeny.cs                | 处理任务给予角色金币的操作                                                                          |
| Saga.Map/Tables/Table Quest/Quest.TakeItem.cs                 | 处理角色取出物品的操作                                                                              |
| Saga.Map/Tables/Table Quest/Quest.FindQuestItem.cs            | 查找任务中的特定物品                                                                               |
| Saga.Map/Tables/Table Quest/Quest.InsertQuest.cs              | 将新任务插入到任务列表中                                                                           |
| Saga.Map/Tables/Table Quest/Quest.Conversation.cs             | 获取任务的对话信息                                                                                 |
| Saga.Map/Tables/Table Quest/Quest.Stepcomplete.cs            | 处理任务的步骤完成操作                                                                             |
| Saga.Map/Tables/Table Quest/Quest.FindPosition.cs             | 查找任务的位置信息                                                                                 |
| Saga.Map/Tables/Table Quest/Quest.Addwapoint.cs              | 添加任务的路径点                                                                                   |
| Saga.Map/Tables/Table Quest/Quest.FreeInventoryCount.cs | 计算角色背包剩余容量。 |
| Saga.Map/Tables/Table Quest/Quest.AddStep.cs | 向任务中添加一个步骤。 |
| Saga.Map/Tables/Table Quest/Quest.UserUpdateActionObjectType.cs | 处理玩家与特定NPC的互动，更新任务目标信息。 |
| Saga.Map/Tables/Table Quest/Quest.Elemenation.cs | 处理任务中的元素化操作。 |
| Saga.Map/Tables/Table Quest/Quest.CurrentNPC.cs | 获取当前NPC的信息。 |
| Saga.Map/Tables/Table Quest/Quest.Questcomplete.cs | 完成一个任务。 |
| Saga.Map/Tables/Table Quest/Quest.Fail.cs | 在任务失败时执行操作。 |
| Saga.Map/Tables/Table Quest/Quest.Clearwaypoint.cs | 移除指定任务的所有航点。 |
| Saga.Map/Tables/Table Quest/Quest.IsSubStepComplete.cs | 判断子步骤是否已完成。 |
| Saga.Map/Tables/Table Quest/Quest.AddSubStep.cs | 向任务中添加一个子步骤。 |
| Saga.Map/Tables/Table Quest/Quest.Substepcomplete.cs | 完成子任务的子步骤。 |
| Saga.Map/Tables/Table Quest/Quest.GetCurrentStep.cs | 获取当前任务的步骤。 |
| Saga.Map/Tables/Table Quest/Quest.GiveExp.cs | 给角色添加经验值。 |
| Saga.Map/Tables/Table Quest/Quest.CheckUserInventory.cs | 检查角色的物品容器。 |
| Saga.Map/Tables/Table Quest/Quest.NpcTakeItem.cs | 从角色的物品容器中移除指定物品。 |
| Saga.Map/Tables/Table Quest/Quest.RestoreDiscardableItem.cs | 恢复可丢弃物品的状态。 |
| Saga.Map/Tables/Table Quest/Quest.GiveItem.cs | 实现了任务系统中给角色赠送物品作为奖励的功能                   |
| Saga.Map/Tables/Table Quest/Quest.NPCDialog.cs | 实现了处理NPC对话的功能，包括注册对话框和处理对话按钮的操作   |
|--------|---------|
| Saga.Map/Tables/Table Additions/Addition.Shared.cs | 未提供具体的代码实现，可能是提供了共享的额外功能             |
| Saga.Map/Tables/Table Additions/Addition.Statpoints.cs | 实现了处理角色属性增加的功能，包括属性点的分配等             |
| Saga.Map/Tables/Table Additions/Addition.Attack.cs | 实现了处理角色攻击属性加成的功能                             |
|--------|---------|
| Saga.Map/Tables/Table Npc Functions/Func.BlackSmith.cs | 实现了黑铁匠的对话和子菜单功能，包括注册对话框和处理按钮的操作 |
| Saga.Map/Tables/Table Npc Functions/Func.KaftraConversation.cs | 实现了与卡夫特拉对话的功能，包括注册对话框和处理按钮的操作   |
| Saga.Map/Tables/Table Npc Functions/Func.Auctioneer.cs | 实现了拍卖师对话和子菜单的功能，包括注册对话框和处理按钮的操作 |
| Saga.Map/Tables/Table Npc Functions/Func.WarperConversation.cs | 实现了传送员对话和子菜单的功能，包括注册对话框和处理按钮的操作 |
| Saga.Map/Tables/Table Npc Functions/Func.QuestConversation.cs | 实现了处理任务对话的功能，包括注册对话框和处理按钮的操作     |
| Saga.Map/Tables/Table Npc Functions/Func.CatheleyaConversation.cs | 实现了和Catheleya对话的功能，包括注册对话框和处理按钮的操作  |
| Saga.Map/Tables/Table Npc Functions/Func.LocationConversation.cs | 实现了处理位置对话框和子菜单的功能，包括注册对话框和处理按钮的操作 |
| Saga.Map/Tables/Table Npc Functions/Func.SkillMasterConversation.cs | 实现了技能大师对话和子菜单的功能，包括注册对话框和处理按钮的操作 |
| Saga.Map/Tables/Table Npc Functions/Func.ShopConversation.cs | 实现了商人对话和子菜单的功能，包括注册对话框和处理按钮的操作 |
| Saga.Map/Tables/Table Npc Functions/Func.EverydayConversation.cs | 实现了每天对话的功能，包括注册对话框和处理按钮的操作         |
| Saga.Map/Tables/Table Npc Functions/Func.TraderConversation.cs | 实现了交易商对话和子菜单的功能，包括注册对话框和处理按钮的操作 |
|--------|---------|
| Saga.Map/Tables/Table Events/Event.RewardList.cs      | 处理事件奖励列表                                 |
| Saga.Map/Tables/Table Events/Event.Participate.cs     | 处理事件参与逻辑                                 |
|--------|---------|
| Saga.Map/Netwok/Internal Client/InternalClient Characters.cs | 处理内部客户端中的角色相关功能             |
| Saga.Map/Netwok/Internal Client/InternalClient-Core.cs | 处理内部客户端核心功能                         |
|--------|---------|
| Saga.Map/Netwok/Client/Client Party.cs                | 处理玩家聚会相关功能                             |
| Saga.Map/Netwok/Client/Client Scenario.cs             | 处理场景任务相关功能                             |
| Saga.Map/Netwok/Client/Client Chatting.cs             | 处理客户端聊天功能                               |
| Saga.Map/Netwok/Client/Client Misc Npc.cs             | 处理NPC相关功能                                 |
| Saga.Map/Netwok/Client/Client Skill.cs                | 处理技能相关功能                                 |
| Saga.Map/Netwok/Client/Client Trading.cs              | 处理交易相关功能                                 |
| Saga.Map/Netwok/Client/Client Market.cs               | 处理市场相关功能                                 |
| Saga.Map/Netwok/Client/Client-Core.cs                 | 处理客户端核心功能                              |
| Saga.Map/Netwok/Client/Client Character Movement.cs   | 处理角色移动相关功能                             |
| Saga.Map/Netwok/Client/Client Questing.cs             | 处理任务相关功能                                 |
| Saga.Map/Netwok/Client/Client Questing Lua Engine.cs  | 处理任务相关功能(Lua引擎)                       |
| Saga.Map/Netwok/Client/Client Misc Movement.cs        | 处理角色移动相关功能                             |
| Saga.Map/Netwok/Client/Client Misc Itemusage.cs          | 管理客户端杂项物品使用的功能                                      |
| Saga.Map/Netwok/Client/Client Shortcut.cs              | 处理客户端快捷方式的功能                                           |
| Saga.Map/Netwok/Client/Client Mail.cs                  | 处理客户端邮件收发的功能                                           |
| Saga.Map/Netwok/Client/Client Friendlist.cs             | 管理客户端好友列表的功能                                          |
|--------|---------|
| Saga.Map/Netwok/Internal Packets/SMSG_CHARACTERLOGINREPLY.cs        | 服务器响应角色登录请求的功能                                        |
| Saga.Map/Netwok/Internal Packets/CMSG_CHARACTERLOGIN.cs          | 客户端发送角色登录请求的功能                                        |
| Saga.Map/Netwok/Internal Packets/CMSG_SETRATES.cs                | 客户端发送设定比率请求的功能                                        |
|--------|---------|
| Saga.Map/Configuration/Config.Manager.Quest.cs              | 管理任务相关的配置的功能                                           |
| Saga.Map/Configuration/Config.Factory.Zone.cs               | 管理区域相关的配置的功能                                           |
| Saga.Map/Configuration/Config.Factory.CharacterConfiguration.cs    | 管理角色配置的功能                                              |
| Saga.Map/Configuration/Config.Factory.SpawnWorldObjects.cs      | 管理世界对象生成的配置的功能                                         |
| Saga.Map/Configuration/Config.Factory.Events.cs              | 管理事件相关的配置的功能                                           |
| Saga.Map/Configuration/Config.ServerVars.cs               | 管理服务器变量的配置的功能                                          |
| Saga.Map/Configuration/Config.Factory.Items.cs               | 管理物品相关的配置的功能                                           |
| Saga.Map/Configuration/Config.Factory.Templates.cs           | 管理模板相关的配置的功能                                           |
| Saga.Map/Configuration/Config.Manager.Console.cs           | 管理控制台相关的配置的功能                                           |
| Saga.Map/Configuration/Config.Manager.Scripting.cs | 配置脚本管理的相关设置。 |
| Saga.Map/Configuration/Config.Factory.Warp.cs | 配置Warp工厂的设置，包括Warp信息的文件列表。 |
| Saga.Map/Configuration/Config.Factory.SpawnMobs.cs | 配置多世界生成的相关信息，包括生成信息的文件列表。 |
| Saga.Map/Configuration/Config.Factory.Portals.cs | 配置门户工厂的设置，包括门户信息的文件列表。 |
| Saga.Map/Configuration/Config.Factory.Addition.cs | 配置添加的文件和引用的设置。 |
| Saga.Map/Configuration/Config.Base.cs | 定义多个配置类和集合，用于管理应用程序的配置信息。 |
| Saga.Map/Configuration/Config.Manager.Database.cs | 配置数据库连接的相关设置，用于管理数据库连接。 |
| Saga.Map/Configuration/Config.Factory.Spells.cs | 配置技能/法术工厂的设置，包括技能信息的文件列表。 |
| Saga.Map/Configuration/Config.CustomSingletonManagers.cs | 配置和管理单例模式的相关配置信息。 |
| Saga.Map/Configuration/Config.Manager.Network.cs | 配置网络管理器的相关设置，包括连接列表、玩家限制等。 |
| Saga.Map/Configuration/Config.Factory.Weaponary.cs | 配置Weaponary工厂的设置，包括Weaponary信息的文件列表。 |
| Saga.Map/Configuration/Config.Factory.Exptable.cs | 配置角色经验、职业经验、武器经验和掉落率修正系数的设置。 |
|--------|---------|
| Saga.Map/Managers/World Managers/Managers.NetworkService.cs | 处理网络服务，包括连接到验证服务器和启动世界服务器。 |
| Saga.Map/Managers/World Managers/Managers.ScriptCompiling.cs | 实现脚本编译器，用于编译脚本程序集。 |
| Saga.Map/Managers/World Managers/Managers.Quests.cs | 管理和处理游戏中的任务。 |
| Saga.Map/Managers/World Managers/Managers.Database.cs | 数据库管理器，处理与数据库的连接和数据操作。 |
| Saga.Map/Managers/World Managers/Managers.Tasks.cs            | 任务管理器，调度和管理各种任务                                           |
| Saga.Map/Managers/World Managers/Managers.ConsoleCommands.cs | 控制台命令管理器，处理服务器的日常操作                                   |
| Saga.Map/Managers/World Factory/Factory.Items.cs              | 物品工厂，用于管理物品的使用和信息                                       |
| Saga.Map/Managers/World Factory/Factory.Zones.cs              | 区域管理器，用于管理游戏中的不同区域                                     |
| Saga.Map/Managers/World Factory/Factory.Additions.cs          | 插件管理器，用于应用和取消应用插件                                       |
| Saga.Map/Managers/World Factory/Factory.Portal.cs             | 传送门管理器，用于管理游戏中的传送门                                     |
| Saga.Map/Managers/World Factory/Factory.SpawnWorldObjects.cs  | 世界对象生成器，用于加载和生成游戏世界中的对象                           |
| Saga.Map/Managers/World Factory/Factory.StatusByLevel.cs      | 等级管理器，处理角色等级相关的信息                                       |
| Saga.Map/Managers/World Factory/Factory.SpawnTemplates.cs     | 生成模板管理器，用于管理NPC的生成模板                                   |
| Saga.Map/Managers/World Factory/Factory.EventManager.cs       | 事件管理器，用于管理游戏中的事件                                         |
| Saga.Map/Managers/World Factory/Factory.Spells.cs             | 技能管理器，用于加载和管理游戏中的技能                                   |
| Saga.Map/Managers/World Factory/Factory.Weaponary.cs          | 武器管理器，用于管理游戏中的武器                                         |
| Saga.Map/Managers/World Factory/Factory.SpawnMultiWorldObjects.cs | 多世界对象生成器，用于加载和生成游戏世界中的多个对象                     |
| Saga.Map/Managers/World Factory/Factory.CharacterConfiguration.cs | 角色配置管理器，用于加载和应用角色的配置信息                             |
| Saga.Map/Managers/World Factory/Factory.ItemDrops.cs          | 物品掉落管理器，处理与物品掉落相关的逻辑                                 |
| Saga.Map/Managers/World Factory/Factory.Warps.cs              | 传送点管理器，用于查找和处理传送点的信息                                 |
|--------|---------|
| Saga.Map/Packets/SMSG_PARTYMEMBERS.cs                               | 发送组队成员的信息                                 |
| Saga.Map/Packets/0x03/SMSG_ACTORINFO.cs                                  | 发送角色信息                                       |
| Saga.Map/Packets/0x03/CMSG_SELECTJOB.cs                                  | 客户端发送选择职业的请求                           |
| Saga.Map/Packets/0x03/CMSG_ACTORCHANGESTATEL.cs                          | 处理角色状态改变的请求                             |
| Saga.Map/Packets/0x03/SMSG_PORTALFAIL.cs                                 | 发送传送门失败的信息                               |
| Saga.Map/Packets/0x03/SMSG_ACTORDELETE.cs                                | 发送删除角色的信息                                 |
| Saga.Map/Packets/0x03/CMSG_SHOWLOVE.cs                                   | 客户端发送显示爱意的请求                           |
| Saga.Map/Packets/0x03/SMSG_SHOWMAPINFO.cs                                | 发送地图信息                                       |
| Saga.Map/Packets/0x03/SMSG_ACTORCHANGESTATE.cs                           | 发送角色状态的改变信息                             |
| Saga.Map/Packets/0x03/SMSG_RESPONSESHOWLOVE.cs                           | 发送响应爱意请求的信息                             |
| Saga.Map/Packets/0x03/CMSG_SENDHOMEPOINT.cs                              | 客户端发送家传送点的请求                           |
| Saga.Map/Packets/0x03/SMSG_ACTORDIVE.cs                                  | 发送角色潜水行为信息                               |
| Saga.Map/Packets/0x03/SMSG_REQUESTSHOWLOVE.cs                            | 发送请求新的爱的承诺的信息                         |
| Saga.Map/Packets/0x03/SMSG_WIDEMOVEMENTSTART.cs                          | 发送广范围移动开始的信息                           |
| Saga.Map/Packets/0x03/SMSG_WIDEMOVEMENTSTOP.cs                           | 发送广范围移动停止的信息                           |
| Saga.Map/Packets/0x03/SMSG_KAFTRAHOMEPOINT.cs                            | 设置玩家kaftra-homepoint位置的信息                  |
| Saga.Map/Packets/0x03/SMSG_LEVELUP.cs                          | 处理角色升级的消息                   |
| Saga.Map/Packets/0x03/SMSG_RETURNMAPLIST.cs                     | 处理返回地图列表的消息               |
| Saga.Map/Packets/0x03/SMSG_UPDATEYAW.cs                         | 处理角色朝向改变的消息               |
| Saga.Map/Packets/0x03/SMSG_ACTORTELEPORT.cs                     | 处理角色传送的消息                   |
| Saga.Map/Packets/0x03/SMSG_MOVEMENTSTART.cs                     | 处理角色移动开始的消息               |
| Saga.Map/Packets/0x03/SMSG_CHARSTATUS.cs                        | 处理角色状态的消息                   |
| Saga.Map/Packets/0x03/CMSG_SENDYAW.cs                           | 发送角色朝向改变的消息               |
| Saga.Map/Packets/0x03/SMSG_ACTORMOVEMENTSTART.cs                | 处理角色移动开始的消息               |
| Saga.Map/Packets/0x03/SMSG_CHANGEJOB.cs                         | 处理角色转职的消息                   |
| Saga.Map/Packets/0x03/SMSG_ACTORSELECTION.cs                    | 处理角色选中的消息                   |
| Saga.Map/Packets/0x03/CMSG_JOBCHANGE.cs                         | 处理角色职业改变的消息               |
| Saga.Map/Packets/0x03/SMSG_MOVEMENTSTOPPED.cs                   | 处理角色移动停止的消息               |
| Saga.Map/Packets/0x03/SMSG_EXTSTATS.cs                          | 处理扩展角色状态的消息               |
| Saga.Map/Packets/0x03/SMSG_BATTLESTATS.cs                       | 处理战斗统计数据的消息               |
| Saga.Map/Packets/0x03/SMSG_SENDMONEYFORJOB.cs                   | 发送金钱给工作的服务器消息           |
| Saga.Map/Packets/0x03/SMSG_CHANGEQUIPMENT.cs                    | 处理角色切换装备的消息               |
| Saga.Map/Packets/0x03/SMSG_JOBLEVELS.cs               | 处理角色职业升级信息的数据包                   |
| Saga.Map/Packets/0x03/CMSG_SHOWLOVECONFIRM.cs        | 处理确认表白请求的数据包                          |
| Saga.Map/Packets/0x03/CMSG_STATUPDATE.cs             | 处理玩家属性更新请求的数据包                        |
| Saga.Map/Packets/0x03/CMSG_MOVEMENTSTART.cs          | 处理玩家移动开始的数据包                          |
| Saga.Map/Packets/0x03/CMSG_USEPORTAL.cs              | 处理玩家使用传送门请求的数据包                       |
| Saga.Map/Packets/0x03/SMSG_TIMEWEATHER.cs            | 更新游戏时间和天气信息的数据包                      |
| Saga.Map/Packets/0x03/SMSG_TAKEDAMAGE.cs             | 处理角色受到伤害的数据包                           |
| Saga.Map/Packets/0x03/CMSG_ACTORFALL.cs              | 处理角色坠落的数据包                            |
| Saga.Map/Packets/0x03/CMSG_MOVEMENTSTOPPED.cs        | 处理角色停止移动的数据包                          |
| Saga.Map/Packets/0x03/SMSG_SENDSTART.cs              | 发送角色转移服务器/地图的数据包                     |
| Saga.Map/Packets/0x03/SMSG_JOBCHANGED.cs             | 处理角色职业变更的数据包                          |
| Saga.Map/Packets/0x03/SMSG_HEALRESULT.cs            | 处理治疗操作结果的数据包                          |
| Saga.Map/Packets/0x03/SMSG_CHARACTERINFO.cs         | 发送角色信息的数据包                            |
| Saga.Map/Packets/0x0D/SMSG_15_PARTMEMBERLOCATION.cs   | 向队伍中所有玩家广播队友位置信息的数据包                 |
| Saga.Map/Packets/0x0D/SMSG_0C_PARTYMEMBERJOB.cs       | 向队伍中所有玩家广播队友职业信息的数据包                 |
| Saga.Map/Packets/0x0D/SMSG_17_PARTYMEMBERLOOT.cs      | 向队伍中所有玩家广播队友拾取物品信息的数据包                |
| Saga.Map/Packets/0x0D/SMSG_03_PARTYQUIT.cs                                           | 发送一个通知，表示有人退出了队伍                             |
| Saga.Map/Packets/0x0D/SMSG_01_PARTYINVITATION.cs                                      | 发送邀请加入团队的数据包                                     |
| Saga.Map/Packets/0x0D/SMSG_0A_PARTYMEMBERSPINFO.cs                                    | 广播更新当前玩家的sp（法力值）信息                           |
| Saga.Map/Packets/0x0D/SMSG_05_PARTYNEWMEMBER.cs                                       | 发送一个通知，表示有新成员加入队伍                           |
| Saga.Map/Packets/0x0D/SMSG_16_PARTYDISMISSED.cs                                       | 发送一个通知，表示解散了队伍                                 |
| Saga.Map/Packets/0x0D/SMSG_07_PARTYSETLEADER.cs                                       | 发送一个通知，表示切换队伍的队长                             |
| Saga.Map/Packets/0x0D/SMSG_08_PARTYMODE.cs                                            | 发送一个通知，表示团队模式设置改变                           |
| Saga.Map/Packets/0x0D/SMSG_0B_PARTYMEMBERCLVL.cs                                      | 广播更新团队成员的当前等级信息                               |
| Saga.Map/Packets/0x0D/SMSG_02_PARTYINVITATIONRESULT.cs                                | 处理派对邀请的结果                                           |
| Saga.Map/Packets/0x0D/SMSG_14_PARTYMEMBERMAPCHANGE.cs                                 | 广播更新团队成员切换地图或区域的信息                         |
| Saga.Map/Packets/0x0D/SMSG_04_PARTYMEMBERINFO.cs                                      | 处理与组队成员信息相关的操作                                 |
| Saga.Map/Packets/0x0D/SMSG_0E_PARTYMEMBERU2.cs                                        | 处理与职业变更相关的数据包                                   |
| Saga.Map/Packets/0x0D/SMSG_0D_PARTYMEMBERJLVL.cs                                      | 广播更新团队成员的职业等级信息                               |
| Saga.Map/Packets/0x0D/SMSG_13_PARTYMEMBERU3.cs                                        | 处理封包相关的操作                                           |
| Saga.Map/Packets/0x0D/SMSG_09_PARTYMEMBERHPINFO.cs                                    | 广播更新当前玩家的血量信息                                   |
| Saga.Map/Packets/0x0D/SMSG_06_PARTYUNKNOWN.cs                                         | 处理一个未知功能的网络数据包                               |
| Saga.Map/Packets/0x0D/SMSG_18_PARTYMEMBERDIED.cs                | 向客户端发送队伍成员死亡的信息                                 |
| Saga.Map/Packets/0x07/SMSG_QUESTCOMPLETE.cs                     | 向客户端发送任务完成的消息                                     |
| Saga.Map/Packets/0x07/SMSG_QUESTLIST.cs                         | 向客户端发送任务列表的信息                                     |
| Saga.Map/Packets/0x07/CMSG_QUESTITEMSTART.cs                    | 处理任务物品开始的网络数据包                                   |
| Saga.Map/Packets/0x07/SMSG_REMOVENAVIGATIONPOINT.cs             | 向客户端发送移除导航点的消息                                   |
| Saga.Map/Packets/0x07/SMSG_QUESTSTEPUPDATE.cs                   | 向客户端发送任务步骤更新的消息                                 |
| Saga.Map/Packets/0x07/SMSG_QUESTREMOVE.cs                       | 向客户端发送任务移除的消息                                     |
| Saga.Map/Packets/0x07/SMSG_QUESTINFO.cs                         | 向客户端发送任务信息的消息                                     |
| Saga.Map/Packets/0x07/SMSG_QUESTSUBSTEPUPDATE.cs                | 向客户端发送任务子步骤更新的消息                               |
| Saga.Map/Packets/0x07/SMSG_QUESTNPCNOTE.cs                      | 向客户端发送任务NPC备注的消息                                  |
| Saga.Map/Packets/0x07/SMSG_REMOVENAVIGATIONPOINT2.cs            | 向客户端发送第二类移除导航点的消息                             |
| Saga.Map/Packets/0x07/SMSG_QUESTREWITEM.cs                      | 向客户端发送任务重新奖励的消息                                 |
| Saga.Map/Packets/0x07/CMSG_QUESTCONFIRMCANCEL.cs                | 处理玩家取消确认任务的网络数据包                             |
| Saga.Map/Packets/0x07/CMSG_QUESTCONFIRM.cs                      | 处理玩家确认任务的网络数据包                                   |
| Saga.Map/Packets/0x07/CMSG_QUESTCOMPLETE.cs                     | 处理玩家完成任务的网络数据包                                   |
| Saga.Map/Packets/0x07/SMSG_QUESTFAIL.cs                         | 向客户端发送任务失败的消息                                     |
| Saga.Map/Packets/0x07/SMSG_QUESTNOTE.cs     | 处理任务注释信息的网络数据包                                 |
| Saga.Map/Packets/0x07/SMSG_QUESTCANCEL.cs   | 处理取消任务的网络数据包                                     |
| Saga.Map/Packets/0x07/SMSG_QUESTCONFIRM.cs  | 处理任务确认的网络数据包                                     |
| Saga.Map/Packets/0x07/SMSG_SENDNAVIGATIONPOINT.cs | 发送导航点信息的网络数据包                          |
| Saga.Map/Packets/0x08/CMSG_REQUESTTRADE.cs  | 处理交易请求的网络数据包                                     |
| Saga.Map/Packets/0x08/CSMG_TRADECCANCEL.cs  | 处理交易取消请求的网络数据包                                 |
| Saga.Map/Packets/0x08/CMSG_TRADECONTENTCONFIRM.cs | 确认交易内容的网络数据包                          |
| Saga.Map/Packets/0x08/SMSG_TRADEINVITATION.cs | 发送交易邀请的数据包                                         |
| Saga.Map/Packets/0x08/SMSG_TRADEITEMOTHER.cs | 处理交易物品的网络数据包                                     |
| Saga.Map/Packets/0x08/SMSG_TRADERESULT2.cs  | 处理交易结果的网络数据包                                     |
| Saga.Map/Packets/0x08/SMSG_TRADEZENY.cs     | 发送交易游戏币的数据包                                       |  
| Saga.Map/Packets/0x08/CMSG_TRADEINVITATIONRESULT.cs | 处理交易邀请结果的网络数据包                   |
| Saga.Map/Packets/0x08/CSMG_TRADECONFIRM.cs  | 处理交易确认的网络数据包                                     |
| Saga.Map/Packets/0x08/SMSG_TRADEZENYOTHER.cs | 处理发送交易游戏币给其他玩家的数据包                           |
| Saga.Map/Packets/0x08/CMSG_TRADEITEM.cs    | 处理交易物品的数据包                                         |
| Saga.Map/Packets/0x08/SMSG_TRADERESULT.cs   | 处理交易结果的网络数据包                                     |
| Saga.Map/Packets/0x08/SMSG_TRADECONFIRM.cs | 发送和处理交易确认的数据包 |
| Saga.Map/Packets/0x08/CMSG_TRADEZENY.cs | 发送设置交易金额的数据包 |
| Saga.Map/Packets/0x08/SMSG_TRADEITEM.cs | 处理交易物品的相关信息的数据包 |
| Saga.Map/Packets/0x01/CMSG_CHAR_CREATE.cs | 处理角色创建的请求数据包 |
| Saga.Map/Packets/0x01/CMSG_CHAR_CREATEREPLY.cs | 角色创建回复的数据包 |
| Saga.Map/Packets/0x01/SMSG_CHAR_SENDLIST.cs | 发送角色列表的数据包 |
| Saga.Map/Packets/0x01/CMSG_CHAR_GET.cs | 处理获取角色信息的请求数据包 |
| Saga.Map/Packets/0x01/SMSG_CHAR_SENDDATA.cs | 发送角色数据的数据包 |
| Saga.Map/Packets/0x01/SMSG_CHAR_CREATEREPLY.cs | 角色创建回复的数据包 |
| Saga.Map/Packets/0x01/CMSG_CHAR_SELECT.cs | 处理选择角色的请求数据包 |
| Saga.Map/Packets/0x01/CMSG_CHAR_REQUESTLIST.cs | 处理请求角色列表的数据包 |
| Saga.Map/Packets/0x01/CMSG_CHAR_DELETE.cs | 处理删除角色的请求数据包 |
| Saga.Map/Packets/0x0F/SMSG_MARKETMESSAGERESULT.cs | 处理市场消息结果的数据包 |
| Saga.Map/Packets/0x0F/CMSG_MARKETREGISTER.cs | 处理在市场上注册物品的请求数据包 |
| Saga.Map/Packets/0x0F/CMSG_MARKETOWNERCOMMENT.cs | 处理在市场上发表评论的请求数据包 |
| Saga.Map/Packets/0x0F/CMSG_MARKETDELETEITEM.cs | 处理从市场中删除物品的请求数据包 |
| Saga.Map/Packets/0x0F/CMSG_MARKETBUY.cs                               | 处理玩家从市场购买物品的请求。                                                   |
| Saga.Map/Packets/0x0F/SMSG_MARKETSEARCH.cs                            | 发送市场搜索结果的数据包。                                                         |
| Saga.Map/Packets/0x0F/SMSG_MARKETSTART.cs                             | 发送市场开始的数据包。                                                             |
| Saga.Map/Packets/0x0F/SMSG_MARKETDELETEITEM.cs                        | 在所有者列表中删除一个物品。                                                       |
| Saga.Map/Packets/0x0F/CMSG_MARKETMESSAGE.cs                           | 设置客户端发送的评论信息。                                                         |
| Saga.Map/Packets/0x0F/SMSG_MARKETREGISTER.cs                          | 在市场上注册一个物品。                                                             |
| Saga.Map/Packets/0x0F/CMSG_MARKETSEARCH.cs                            | 处理客户端的市场搜索请求。                                                         |
| Saga.Map/Packets/0x0F/SMSG_MARKETOWNERSEARCH.cs                       | 发送关于用户所有物品的市场信息的数据包给客户端。                                   |
| Saga.Map/Packets/0x0F/SMSG_MARKETMESSAGE.cs                           | 发送购买物品成功或出现未知数据库错误的通知。                                       |
| Saga.Map/Packets/0x0F/SMSG_MARKETCOMMENT.cs                           | 发送用户请求查看的评论消息。                                                       |
| Saga.Map/Packets/0x0F/SMSG_MARKETBUY.cs                               | 发送购买物品的数据包。                                                             |
| Saga.Map/Packets/0x0F/CMSG_MARKETGETCOMMENT.cs                        | 处理从玩家接收到的市场评论获取请求。                                               |
| Saga.Map/Packets/0x0F/CMSG_MARKETSEARCHOWNERITEMS.cs                  | 处理客户端查询自己物品的请求。                                                     |
| Saga.Map/Packets/0x0E/CMSG_PARTYKICK.cs                               | 处理在游戏中踢出指定用户的请求。                                                   |
| Saga.Map/Packets/0x0E/CMSG_PARTYINVITE.cs                             | 处理邀请其他玩家加入组队的请求。                                                   |
| Saga.Map/Packets/0x0E/CMSG_PARTYMODE.cs                               | 处理更改队伍的组队模式的请求。                                                     |
| Saga.Map/Packets/0x0E/CMSG_PARTYINVITE_LOCAL.cs | 处理本地场景中邀请玩家加入队伍的数据包                             |
| Saga.Map/Packets/0x0E/SMSG_ERROR.cs          | 处理错误消息的发送                                        |
| Saga.Map/Packets/0x0E/CMSG_PARTYINVITECANCEL.cs    | 处理取消队伍邀请的数据包                                     |
| Saga.Map/Packets/0x0E/CMSG_PARTYSETLEADER.cs   | 处理设置下一个团队队长的请求数据包                               |
| Saga.Map/Packets/0x0E/CMSG_PARTYINVITATIONACCEPT.cs | 处理接受邀请加入队伍的信息数据包                                |
| Saga.Map/Packets/0x0E/CMSG_PARTYQUIT.cs        | 处理退出队伍的数据包                                         |
| Saga.Map/Packets/0x0A/SMSG_ADDSHORTCUT.cs     | 用于添加快捷方式的数据包                                      |
| Saga.Map/Packets/0x0A/SMSG_DELETESHORTCUT.cs   | 处理删除快捷方式的数据包                                      |
| Saga.Map/Packets/0x0A/CMSG_DELETESHORTCUT.cs   | 处理删除快捷方式请求的数据包                                    |
| Saga.Map/Packets/0x0A/CMSG_ADDSHORTCUT.cs     | 处理添加快捷方式请求的数据包                                    |
| Saga.Map/Packets/0x13/SMSG_FRIENDLIST_UNREGISTER.cs | 处理取消注册好友列表条目的数据包                                |
| Saga.Map/Packets/0x13/SMSG_BLACKLIST_UNREGISTER.cs | 处理取消注册黑名单条目的数据包                                |
| Saga.Map/Packets/0x13/SMSG_BLACKLIST_REGISTER.cs   | 处理注册新的黑名单条目的数据包                                 |
| Saga.Map/Packets/0x13/SMSG_FRIENDLIST_REGISTER.cs | 处理注册新的好友列表条目的数据包                                |
| Saga.Map/Packets/0x13/SMSG_FRIENDLIST_LOGINNOTIFY.cs | 处理好友登录通知的数据包                                      |
| Saga.Map/Packets/0x13/SMSG_BLACKLIST_REFRESH.cs     | 处理刷新黑名单的数据包                                       |
| Saga.Map/Packets/0x13/SMSG_FRIENDLIST_REFRESH.cs               | 刷新好友列表                             |
| Saga.Map/Packets/0x06/CMSG_ATTRIBUTES.cs               | 请求目标怪物的额外信息                                 |
| Saga.Map/Packets/0x06/CMSG_PERSONALREQUEST.cs            | 发送个人请求确认或拒绝的数据包                |
| Saga.Map/Packets/0x06/SMSG_SHOPZENYUPDATE.cs           | 更新商店的游戏货币数量          |
| Saga.Map/Packets/0x06/SMSG_SUPPLYLIST.cs              | 显示装备交易供应列表           |
| Saga.Map/Packets/0x06/SMSG_LEAVENPC.cs                 | 强制终止与NPC对话                 |
| Saga.Map/Packets/0x06/CMSG_RECEIVEEVENTITEM.cs         | 请求接收事件物品                 |
| Saga.Map/Packets/0x06/SMSG_EVENTCUPONRESULT.cs         | 发送事件奖励的成功/失败消息                   |
| Saga.Map/Packets/0x06/CMSG_NPCSHOPBUY.cs               | 请求购买NPC商店物品                 |
| Saga.Map/Packets/0x06/SMSG_ACTORANIMATION.cs           | 触发角色动画效果                 |
| Saga.Map/Packets/0x06/SMSG_REBUYLIST.cs                | 显示角色重新购买列表                |
| Saga.Map/Packets/0x06/SMSG_HATEINFO.cs                 | 发送怪物对玩家的仇恨信息                 |
| Saga.Map/Packets/0x06/SMSG_EVENTINFO.cs                | 发送事件信息到客户端                 |
| Saga.Map/Packets/0x06/CMSG_NPCMENU.cs                  | 请求与NPC进行交互菜单                 |
| Saga.Map/Packets/0x06/SMSG_EVENTSUCCESS.cs             | 显示用户参与事件的成功消息                  |
| Saga.Map/Packets/0x06/SMSG_EVENTINFO2.cs               | 发送事件信息到客户端（其他类型）                    |
| Saga.Map/Packets/0x06/SMSG_WARPDIALOG.cs | 发送包含可选择传送点列表的数据包 |
| Saga.Map/Packets/0x06/SMSG_ITEMINFO.cs | 发送新的物品角色给角色的数据包 |
| Saga.Map/Packets/0x06/SMSG_EVENTUSERNAME.cs | 发送事件用户名字的消息 |
| Saga.Map/Packets/0x06/CMSG_SENDCHAT.cs | 处理客户端发送的聊天消息 |
| Saga.Map/Packets/0x06/CMSG_DROPSELECT.cs | 获取指定物品的详细信息 |
| Saga.Map/Packets/0x06/CMSG_DROPLIST.cs | 获取怪物掉落物品列表的请求 |
| Saga.Map/Packets/0x06/CMSG_NPCREBUY.cs | 处理重新购买物品的请求 |
| Saga.Map/Packets/0x06/CMSG_SELECTBUTTON.cs | 处理客户端发送的选择按钮的请求 |
| Saga.Map/Packets/0x06/SMSG_NPCCHAT.cs | NPC对话的数据包 |
| Saga.Map/Packets/0x06/SMSG_SUPPLYMENU.cs | 发送交易菜单的子列表和所需物品的列表 |
| Saga.Map/Packets/0x06/CMSG_SELECTEVENTINFO.cs | 处理选择事件信息的请求 |
| Saga.Map/Packets/0x06/CMSG_NPCLOCATIONSELECT.cs | NPC位置选择的请求 |
| Saga.Map/Packets/0x06/SMSG_EQUIPMENTTRADINGLIST.cs | 发送可交易物品列表的数据包 |
| Saga.Map/Packets/0x06/SMSG_CHANGEATKTYPE.cs | 发送改变攻击类型的数据包 |
| Saga.Map/Packets/0x06/SMSG_NPCASKLOCATION.cs | 发送NPC询问位置的消息 |
| Saga.Map/Packets/0x06/CMSG_SUPPLYSELECT.cs | 处理交易选择的请求 |
| Saga.Map/Packets/0x06/CMSG_WARP.cs                | 向服务器发送选择传送位置的数据包                 |
| Saga.Map/Packets/0x06/CMSG_NPCSHOPSELL.cs         | 向服务器发送NPC商店销售物品的数据包                |
| Saga.Map/Packets/0x06/CMSG_HATEINFO.cs            | 向服务器发送选择怪物的仇恨值信息的数据包             |
| Saga.Map/Packets/0x06/SMSG_ACTORUPDATEICON.cs     | 向客户端发送更新角色图标的数据包                 |
| Saga.Map/Packets/0x06/SMSG_NPCMENU.cs             | 向客户端发送NPC菜单项的数据包                   |
| Saga.Map/Packets/0x06/SMSG_ITEMUPDATE.cs          | 向客户端发送更新物品的数据包                    |
| Saga.Map/Packets/0x06/SMSG_NPCINFO.cs             | 向客户端发送NPC信息的数据包                     |
| Saga.Map/Packets/0x06/SMSG_KAFTRASAVEPOSITION.cs  | 向客户端发送保存位置信息的数据包                  |
| Saga.Map/Packets/0x06/SMSG_NPCSPEECH.cs           | 向客户端发送NPC对话信息的数据包                   |
| Saga.Map/Packets/0x06/CMSG_SUPPLYEXCHANGE.cs      | 向服务器发送交换货物的数据包                    |
| Saga.Map/Packets/0x06/SMSG_SENDINVENTORY.cs       | 向客户端发送用户掉落物品列表的数据包               |
| Saga.Map/Packets/0x06/CMSG_NPCCHAT.cs             | 向服务器发送与NPC交谈的请求数据包                 |
| Saga.Map/Packets/0x06/SMSG_SUPPLYLISTRESULT.cs    | 向客户端发送交易结果的数据包                    |
| Saga.Map/Packets/0x06/SMSG_NPCASKLOCATIONSRC.cs   | 向客户端发送NPC请求位置源数据包                  |
| Saga.Map/Packets/0x10/SMSG_SCENARIOEVENTEND.cs    | 向客户端发送场景事件结束的数据包                  |
| Saga.Map/Packets/0x10/SMSG_SCENARIOSTEPUPDATE.cs  | 向客户端发送场景步骤更新的数据包                  |
| Saga.Map/Packets/0x10/SMSG_SCENARIOEVENT.cs | 发送场景事件给客户端的数据包 |
| Saga.Map/Packets/0x10/SMSG_SCENARIOSTEPCOMPLETE.cs | 发送场景步骤完成给客户端的数据包 |
| Saga.Map/Packets/0x10/SMSG_INITIALIZESCENARIO.cs | 发送初始化场景任务给客户端的数据包 |
| Saga.Map/Packets/0x10/SMSG_SCENARIOEVENTBEGIN.cs | 发送场景事件开始给客户端的数据包 |
| Saga.Map/Packets/0x10/SMSG_SCENARIOCOMPLETE.cs | 发送场景完成给客户端的数据包 |
| Saga.Map/Packets/0x10/SMSG_SCENARIOMSG.cs | 发送场景消息给客户端的数据包 |
| Saga.Map/Packets/0x09/CMSG_OFFENSIVESKILLUSE.cs | 处理客户端发出的攻击技能使用的请求 |
| Saga.Map/Packets/0x09/SMSG_SKILLREMOVE.cs | 发送移除技能给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_SKILLEFFECT.cs | 发送技能效果给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_SKILLADD.cs | 发送添加技能给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_ADDSPECIALSKILLREPLY.cs | 发送添加特殊技能回复给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_SKILLTOGLE.cs | 发送技能切换给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_SENDSPECIALSKILLS.cs | 发送特殊技能列表给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_SKILLLEARN.cs | 发送学习技能给客户端的数据包 |
| Saga.Map/Packets/0x09/SMSG_LISTSPECIALSKILLS.cs | 发送特殊技能列表给客户端的数据包 |
| Saga.Map/Packets/0x09/CMSG_ITEMTOGLE.cs | 处理客户端发出的激活物品请求 |
| Saga.Map/Packets/0x09/CMSG_SKILLTOGLE.cs | 处理客户端发送的技能切换请求                             |
| Saga.Map/Packets/0x09/SMSG_SKILLCASTCANCEL.cs| 通知客户端技能施放被取消/中断                              |
| Saga.Map/Packets/0x09/CMSG_SKILLCAST.cs | 处理客户端发送的技能施放请求                               |
| Saga.Map/Packets/0x09/CMSG_SKILLLEARN.cs | 处理客户端使用技能书学习新技能的请求                       |
| Saga.Map/Packets/0x09/CMSG_REMOVESPECIALSKILL.cs | 处理客户端移除特殊技能的请求                           |
| Saga.Map/Packets/0x09/CMSG_WANSTSETSPECIALLITY.cs | 处理客户端设置特殊技能的请求                             |
| Saga.Map/Packets/0x09/SMSG_BATTLESKILL.cs | 向客户端发送可用技能列表                                  |
| Saga.Map/Packets/0x09/SMSG_SENDBOOKLIST.cs | 向客户端发送技能书的列表                                  |
| Saga.Map/Packets/0x09/SMSG_SKILLCAST.cs | 发送技能效果到客户端                                       |
| Saga.Map/Packets/0x09/SMSG_SETSPECIALSKILL.cs | 在指定槽位上添加特殊技能                                   |
| Saga.Map/Packets/0x09/CMSG_SETSPECIALSKILL.cs | 处理客户端设置特殊技能的请求                             |
| Saga.Map/Packets/0x09/SMSG_REMOVESPECIALSKILL.cs | 通知客户端一个特殊技能已被移除                             |
| Saga.Map/Packets/0x09/CMSG_SKILLCASTCANCEL.cs | 处理客户端取消/中断技能施放的请求                           |
| Saga.Map/Packets/0x09/SMSG_OFFENSIVESKILL.cs | 发送选择用户执行技能的数据包                               |
| Saga.Map/Packets/0x09/SMSG_OFFENSIVESKILLFAILED.cs | 通知客户端技能执行失败                                 |
| Saga.Map/Packets/0x09/SMSG_ITEMTOGGLE.cs | 通知客户端一个技能已经从物品中调用                         |
| Saga.Map/Packets/0x04/SMSG_SENDWHISPER.cs             | 发送私聊消息的网络数据包                                    |
| Saga.Map/Packets/0x04/CMSG_SENDWHISPER.cs             | 处理发送私聊消息的功能                                     |
| Saga.Map/Packets/0x04/SMSG_WHISPERERROR.cs            | 处理私聊错误信息                                         |
| Saga.Map/Packets/0x04/SMSG_SENDCHAT.cs                | 发送聊天信息的网络数据包                                    |
| Saga.Map/Packets/0x11/CMSG_TAKESCREENSHOT.cs          | 处理截屏请求的功能                                        |
| Saga.Map/Packets/0x11/CMSG_SELECTCHANNEL.cs           | 处理选择通道的功能                                        |
| Saga.Map/Packets/0x05/SMSG_WEAPONCREATE.cs            | 处理武器创建的功能                                        |
| Saga.Map/Packets/0x05/SMSG_USEDYEITEM.cs              | 处理使用染料物品的功能                                      |
| Saga.Map/Packets/0x05/SMSG_WEAPONCHANGE.cs            | 处理武器变更的功能                                        |
| Saga.Map/Packets/0x05/SMSG_EQUIPMENTLIST.cs           | 发送装备列表的功能                                         |
| Saga.Map/Packets/0x05/SMSG_UNKNOWNERROR.cs            | 处理未知错误消息                                         |
| Saga.Map/Packets/0x05/SMSG_WEAPONLIST.cs              | 发送武器列表的功能                                         |
| Saga.Map/Packets/0x05/SMSG_SHOPLIST.cs                | 发送商店物品列表的功能                                       |
| Saga.Map/Packets/0x05/SMSG_ADDITIONEND.cs             | 处理给定玩家的附加图标删除请求                                  |
| Saga.Map/Packets/0x05/CMSG_USEDYE.cs                  | 处理使用染料的功能                                         |
| Saga.Map/Packets/0x05/SMSG_INVENTORYLIST.cs           | 发送玩家物品清单的功能                                       |
| Saga.Map/Packets/0x05/CMSG_USEWEAPONADMISSION.cs | 处理玩家使用武器准入的数据包 |
| Saga.Map/Packets/0x05/CMSG_WEAPONCHANGESUFFIX.cs | 处理玩家改变武器后缀的数据包 |
| Saga.Map/Packets/0x05/CMSG_SORTINVENTORYLIST.cs | 处理玩家请求排序背包物品的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONMAX.cs | 发送解锁武器数量的数据包 |
| Saga.Map/Packets/0x05/SMSG_STORAGELIST.cs | 发送存储列表的数据包 |
| Saga.Map/Packets/0x05/SMSG_ENCHANTMENT.cs | 处理武器附魔的数据包 |
| Saga.Map/Packets/0x05/SMSG_ADDITIONLIST.cs | 发送附加项列表的数据包 |
| Saga.Map/Packets/0x05/CMSG_WEAPONSWITCH.cs | 处理玩家切换武器套装的数据包 |
| Saga.Map/Packets/0x05/SMSG_DELETEITEM.cs | 删除物品的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONMOVE.cs | 处理玩家移动武器的数据包 |
| Saga.Map/Packets/0x05/SMSG_UPDATEITEM.cs | 更新物品的数据包 |
| Saga.Map/Packets/0x05/SMSG_USEQUESTITEM.cs | 处理玩家使用任务物品的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONUPGRADE.cs | 处理武器升级的数据包 |
| Saga.Map/Packets/0x05/CMSG_USESUPPLEMENTSTONE.cs | 处理玩家使用补充石的数据包 |
| Saga.Map/Packets/0x05/SMSG_MOVEREPLY.cs | 发送物品移动回复的数据包 |
| Saga.Map/Packets/0x05/CMSG_WEAPONAUGE.cs | 处理玩家改变武器槽位的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONUNLOCK.cs | 发送一个解锁武器的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONNAME.cs | 发送一个包含武器名称的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONSWITCH.cs | 发送一个切换武器的数据包 |
| Saga.Map/Packets/0x05/SMSG_SHOWMAP.cs | 发送一个展示地图信息的数据包 |
| Saga.Map/Packets/0x05/CMSG_WEAPONSMOVE.cs | 处理玩家武器移动的数据包 |
| Saga.Map/Packets/0x05/SMSG_SHOWWEAPON.cs | 发送一个展示武器信息的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONNEWCHANGESUFFIX.cs | 发送一个武器修改后缀的数据包 |
| Saga.Map/Packets/0x05/SMSG_WEAPONCHANGESUFFIX.cs | 发送一个武器更改后缀的数据包 |
| Saga.Map/Packets/0x05/CMSG_REPAIRITEM.cs | 处理修理物品的数据包 |
| Saga.Map/Packets/0x05/CMSG_DELETEITEM.cs | 处理删除物品的数据包 |
| Saga.Map/Packets/0x05/SMSG_ADDITIONBEGIN.cs | 发送添加属性开始的数据包 |
| Saga.Map/Packets/0x05/SMSG_WAREHOUSEMONEY2.cs | 发送仓库金币信息的数据包 |
| Saga.Map/Packets/0x05/CMSG_WEAPONUPGRADE.cs | 处理武器升级的数据包 |
| Saga.Map/Packets/0x05/CMSG_MOVEITEM.cs | 处理物品移动的数据包 |
| Saga.Map/Packets/0x05/SMSG_ITEMADJUST.cs | 发送物品调整信息的数据包 |
| Saga.Map/Packets/0x05/CMSG_USEMAP.cs | 处理使用地图的数据包 |
| Saga.Map/Packets/0x05/CMSG_STATRESETPOTION.cs                      | 玩家请求重置属性点的数据包                 |
| Saga.Map/Packets/0x05/SMSG_WEAPONADJUST.cs                         | 调整武器属性的数据包                       |
| Saga.Map/Packets/0x05/CMSG_WEAPONCHANGESUFFIX2.cs                  | 玩家请求更改武器后缀的数据包               |
| Saga.Map/Packets/0x05/SMSG_ADDITEM.cs                              | 向玩家添加物品的数据包                     |
| Saga.Map/Packets/0x05/SMSG_USESUPPLEMENTSTONE.cs                   | 使用补充石进行升级的数据包                 |
| Saga.Map/Packets/0x05/SMSG_NPCDROPLISTRESULT.cs                    | NPC掉落列表结果的数据包                    |
| Saga.Map/Packets/0x05/SMSG_MOVEITEM.cs                             | 处理物品移动操作的数据包                   |
| Saga.Map/Packets/0x05/CMSG_SORTSTORAGELIST.cs                      | 请求对储物箱中的物品进行排序的数据包       |
| Saga.Map/Packets/0x05/SMSG_WAREHOUSEMONEY.cs                       | 向仓库添加金币的数据包                     |
| Saga.Map/Packets/0x05/SMSG_SENDZENY.cs                             | 发送zeny数量的数据包                       |
| Saga.Map/Packets/0x0C/CMSG_MAILCLEAR.cs                            | 取消邮件发送的数据包                       |
| Saga.Map/Packets/0x0C/CMSG_MAILCANCEL.cs                           | 取消邮件发送的数据包                       |
| Saga.Map/Packets/0x0C/SMSG_MAILCLEARAWNSER.cs                      | 邮件清除回复的数据包                       |
| Saga.Map/Packets/0x0C/CMSG_SENDMAIL.cs                             | 发送邮件的数据包                           |
| Saga.Map/Packets/0x0C/SMSG_MAILOUTDATA.cs                          | 邮件发送数据的数据包                       |
| Saga.Map/Packets/0x0C/SMSG_MAILARRIVED.cs                          | 邮件到达通知的数据包                       |
| Saga.Map/Packets/0x0C/CMSG_GETZENYATTACHMENT.cs                       | 处理请求获取选定邮件附件的数据包                   |
| Saga.Map/Packets/0x0C/SMSG_MAILAUCTION.cs                             | 向客户端发送拍卖行邮件的回复数据包                   |
| Saga.Map/Packets/0x0C/SMSG_MAILZENYAWNSER.cs                          | 处理发送附带货币的邮件的回复数据包                   |
| Saga.Map/Packets/0x0C/SMSG_MAILDATA.cs                                | 传输收件箱中的邮件数据到客户端的数据包                 |
| Saga.Map/Packets/0x0C/CMSG_GETITEMATTACHMENT.cs                        | 处理请求获取选择邮件附件的数据包                    |
| Saga.Map/Packets/0x0C/SMSG_MAILITEMAWNSER.cs                           | 向客户端发送邮件附件操作回复的数据包                  |
| Saga.Map/Packets/0x0C/CMSG_REQUESTINBOX.cs                            | 处理请求查看收件箱中邮件的数据包                     |
| Saga.Map/Packets/0x0C/CMSG_GETMAILOUTBOX.cs                            | 处理请求查看发件箱中邮件的数据包                     |
| Saga.Map/Packets/0x0C/CMSG_DELETEMAIL.cs                              | 处理请求删除选定邮件的数据包                       |
| Saga.Map/Packets/0x0C/SMSG_MAILLISTOUTBOX.cs                          | 向客户端发送发件箱中的邮件列表数据包                  |
| Saga.Map/Packets/0x0C/CMSG_GETMAIL.cs                                 | 处理请求获取选定邮件内容的数据包                     |
| Saga.Map/Packets/0x0C/CMSG_REQUESTOUTBOX.cs                           | 处理请求查看发件箱中邮件的数据包                     |
| Saga.Map/Packets/0x0C/SMSG_MAILSENDAWNSER.cs                          | 向客户端发送邮件发送操作的确认数据包                  |
| Saga.Map/Packets/0x0C/SMSG_MAILERROR.cs                               | 向客户端发送邮件操作错误的数据包                     |
| Saga.Map/Packets/0x0C/SMSG_MAILCANCELAWNSER.cs                        | 向客户端发送邮件取消操作的确认数据包                  |
| Saga.Map/Packets/0x0C/SMSG_MAILLIST.cs                                | 向客户端发送收件箱中的邮件列表数据包                  |
| Saga.Map/Packets/0x0C/SMSG_MAILDELETEAWNSER.cs | 发送邮件删除确认消息 |
| Saga.Map/Packets/0x00/CMSG_INTERNAL_CHARACTERDELETE.cs | 处理服务器内部角色删除请求消息 |
| Saga.Map/Packets/0x00/SMSG_FINDCHARACTERDETAILS.cs | 发送角色详细信息的数据包 |
| Saga.Map/Packets/0x00/CMSG_PING.cs | 处理PING请求数据包 |
| Saga.Map/Packets/0x00/SMSG_RELEASESESSION.cs | 发送服务器释放会话消息 |
| Saga.Map/Packets/0x00/CMSG_LOGIN.cs | 处理登录请求的数据包 |
| Saga.Map/Packets/0x00/SMSG_WORLDINSTANCE.cs | 表示世界实例消息数据包 |
| Saga.Map/Packets/0x00/CMSG_FINDCHARACTERS.cs | 处理查找角色请求的数据包 |
| Saga.Map/Packets/0x00/CMSG_WORLDINSTANCEACK.cs | 处理世界实例确认的数据包 |
| Saga.Map/Packets/0x00/SMSG_MAINTENANCELEAVE.cs | 发送离开维护模式消息的数据包 |
| Saga.Map/Packets/0x00/SMSG_KICKSESSION.cs | 发送踢出会话消息的数据包 |
| Saga.Map/Packets/0x00/SMSG_FINDCHARACTERS.cs | 发送角色查找结果消息的数据包 |
| Saga.Map/Packets/0x00/SMSG_MAINTENANCEENTER.cs | 发送进入维护模式消息的数据包 |
| Saga.Map/Packets/0x00/SMSG_PONG.cs | 发送PING回复消息的数据包 |
| Saga.Map/Packets/0x00/SMSG_INTERNAL_CHARACTERDELETEREPLY.cs | 发送服务器内部角色删除回复消息的数据包 |
| Saga.Map/Packets/0x00/CMSG_INTERNAL_CHARACTERCREATE.cs | 处理服务器内部角色创建请求消息的数据包 |
| Saga.Map/Packets/0x00/CMSG_KILLSESSION.cs                  | 发送玩家状态改变请求到服务器                       |
| Saga.Map/Packets/0x00/CMSG_FINDCHARACTERDETAILS.cs         | 发送查询角色详情的请求到服务器                      |
| Saga.Map/Packets/0x12/CMSG_BLACKLIST_REFRESH.cs            | 发送刷新黑名单请求到服务器                       |
| Saga.Map/Packets/0x12/CMSG_FRIENDLIST_REFRESH.cs           | 发送刷新好友列表请求到服务器                      |
| Saga.Map/Packets/0x12/CMSG_BLACKLIST_UNREGISTER.cs         | 发送删除黑名单注册请求到服务器                      |
| Saga.Map/Packets/0x12/CMSG_BLACKLIST_REGISTER.cs           | 发送添加黑名单注册请求到服务器                      |
| Saga.Map/Packets/0x12/CMSG_FRIENDLIST_REGISTER.cs          | 发送添加好友注册请求到服务器                       |
| Saga.Map/Packets/0x12/SMSG_SCREENSHOTALLOWED.cs            | 处理服务器对于截图请求的响应信息                     |
| Saga.Map/Packets/0x12/CMSG_FRIENDLIST_UNREGISTER.cs        | 发送删除好友注册请求到服务器                       |



### Saga.Map.Utils

| 文件                                              | 功能                                             |
| ------------------------------------------------- | ------------------------------------------------ |
| Utils/Resources/SingletonNotificationStrings.resx                 | 存储预加载的通知消息字符串资源                   |
| Utils/Resources/SingletonNotificationStrings.Designer.cs|查找本地化字符串的资源文件。|
| Utils/Interfaces/IArtificialIntelligence.cs                        | 定义处理人工智能行为的接口                         |
| Utils/Interfaces/OpenBook.cs                                       | 定义用于处理打开书籍的接口                       |
| Utils/Interfaces/IDatabase.cs                                      | 定义数据管理接口，用于连接和交互数据库             |
| Utils/Interfaces/ISelectable.cs                                    | 定义可选择对象的能力接口                           |
| Utils/Interfaces/ILootable.cs                                      | 标记对象是否为战利品的接口                         |
| Utils/Interfaces/IQueryProvider.cs                                 | 定义查询提供程序接口                               |
| Utils/Definitions/IO/ShopReader.cs                                     | 读取商店信息的工具类                             |
| Utils/Definitions/IO/TraderReader.cs                                   | 读取交易者信息的工具类                           |
| Utils/Definitions/IO/GuideReader.cs                                    | 读取指南信息的工具类                             |
| Utils/Definitions/IO/DialogReader.cs                                   | 读取对话框信息的工具类                           |
| Utils/Definitions/Paths/Path.Waypoints.cs                                 | 处理路径的类，包含路径点信息                       |
| Utils/Definitions/Misc/TradeSession.cs                                   | 处理交易会话的类                                 |
| Utils/Definitions/Misc/CommaDelimitedString.cs                           | 处理逗号分隔字符串的类                             |
| Utils/Definitions/Misc/BoundingBox.cs                                    | 创建边界框并进行碰撞检测的类                       |
| Utils/Definitions/Misc/AuctionArgument.cs                                | 用于拍卖的参数类                                 |
| Utils/Definitions/Misc/Rag2Container.cs                   | 提供资源管理和路径处理的功能                              |
| Utils/Definitions/Misc/AdditionState.cs                   | 表示附加状态并具有更新和过期功能                          |
| Utils/Definitions/Misc/MediumReference.cs                 | 提供缓存和自动销毁机制的功能                              |
| Utils/Definitions/Misc/QueryParameterCollection.cs        | 用于传递数据库查询参数的集合类                            |
| Utils/Definitions/Misc/Skill.cs                           | 表示游戏技能的相关信息                                    |
| Utils/Definitions/Misc/ShipZone.cs                        | 管理船舶区域的乘客和船上乘客的信息                        |
| Utils/Definitions/Misc/MarketSearchArgument.cs            | 存储市场搜索的参数值                                      |
| Utils/Definitions/Misc/Mail.cs                            | 表示邮件的相关信息，包括收件人、主题、内容等              |
| Utils/Definitions/Misc/PartySession.cs                    | 管理团队会话，包含多个角色                              |
| Utils/Definitions/Misc/SpellArgument.cs                   | 处理技能相关参数和逻辑                                    |
| Utils/Definitions/Misc/Pool.cs                            | 对象池管理的泛型类                                        |
| Utils/Definitions/Misc/MailItem.cs                        | 表示邮件的物品附件                                        |
| Utils/Definitions/Misc/Heightmap.cs                       | 存储地图的高度信息                                        |
| Utils/Definitions/Misc/Matrix.cs                          | 执行矩阵转换操作                                          |
| Utils/Structures/EventItem.cs                       | 用于在数据库参数中使用的结构体                            |
| Utils/Structures/HateCollection.cs                  | 管理对象的仇恨级别                                        |
| Utils/Structures/AdditionTypes.cs | 定义了用于加法运算的两个结构体 |
| Utils/Structures/GMCommand.cs | 定义了GM指令的结构体和属性 |
| Utils/Structures/Rag2Collection.cs | 实现了用于存储和管理Rag2Items的集合类 |
| Utils/Structures/TradelistContainer.cs | 提供了交易列表容器的功能 |
| Utils/Structures/BaseTradelist.cs | 定义了基础的交易列表类和结构体 |
| Utils/Structures/NpcFunction.cs | 包含了NPC函数的基类和相关方法 |
| Utils/Structures/ShopCollection.cs | 实现了商店集合的功能 |
| Utils/Structures/Rotator.cs | 定义了旋转器结构和相关方法 |
| Utils/Structures/BaseShopCollection.cs | 提供了基础的商店集合类 |
| Utils/Structures/WeaponCollection.cs | 用于管理武器的集合类 |
| Utils/Structures/Shoplist.cs | 实现了商店列表的功能 |
| Utils/Structures/Structures.cs | 定义了多个结构体和类，包含角色、商店等相关信息 |
| Utils/Structures/JobChangeCollection.cs | 处理角色职业转换的集合类 |
| Utils/Structures/Point.cs | 定义了三维坐标点的结构体 |
| Utils/Structures/BookstoreCollection.cs | 实现了书店集合的功能 |
| Utils/Enumarations/DialogTypes.cs | 定义了对话框按钮类型的枚举 |
| Utils/Enumarations/AdditionBonus.cs | 定义生成数字和对应值的包含在字典中的附加奖励的枚举类型 |
| Utils/Enumarations/GeneralErrors.cs | 定义一系列通用错误的枚举值，如角色等级不够、性别不匹配等 |
| Utils/Enumarations/PartyErrors.cs | 定义与团队有关的错误情况的枚举值，如加入团队被拒绝、团队不存在等 |
| Utils/Enumarations/TradeResults.cs | 定义交易结果的枚举类型，包括成功交易、物品不足等 |
| Utils/Enumarations/JobTypes.cs | 列出不同职业类型的枚举值 |
| Utils/Enumarations/SkillContext.cs | 定义技能的不同上下文的枚举类型 |
| Utils/Enumarations/ZoneType.cs | 定义地图的类型的枚举值，如地牢、村庄等 |
| Utils/Enumarations/ItemUpdateReasons.cs | 定义物品更新的原因的枚举值，如获得职业等级、经验等 |
| Utils/Enumarations/WeaponTypes.cs | 列举不同的武器类型的枚举值 |
| Utils/Enumarations/Reasons_CharInfo.cs | 定义角色更新原因的枚举值，如获得职业等级、经验等 |
| Utils/Enumarations/WeatherTypes.cs | 列举不同天气类型的枚举值 |
| Utils/Enumarations/TradeSupplyErrors.cs | 定义交易供应错误的枚举值，如物品不足、金钱不足等 |
| Utils/Enumarations/Stances.cs | 定义不同姿势的枚举值，如站立、坐下、躺下等 |
| Utils/Enumarations/Reasons_TakeDamage.cs | 定义造成伤害的原因的枚举值，如摔倒、窒息等 |
| Utils/Enumarations/SearchFlags.cs | 标识不同搜索条件的枚举值，如角色、地图物品等 |
| Utils/Library/CommonFunctions.cs | 提供了一系列常用功能方法，包括处理NPC对话、更新角色信息、发送战斗状态等 |
|Utils/Library/Common.Experience.cs|处理角色经验和升级的相关操作。|
|Utils/Library/Common.Items.cs|管理角色物品和添加物品的公共功能。|
|Utils/Library/Common.Special.cs|提供一些特殊功能，如获取购物清单、传送表和战利品列表。|
|Utils/Library/CommonDialogs.cs|打开对话框显示特殊技能列表的功能。|
|Utils/Library/Common.Actions.cs|执行特定操作，如踢出角色、设置GM级别等。|
|Utils/Library/Generator.Random.cs|生成随机数的工具类。|
|Utils/Library/Mathemetics.Yaw.cs|处理角度值的转换和范围判断的数学工具类。|
|Utils/Library/Common.Errors.cs|处理错误信息的公共方法。|
|Utils/Library/Common.Durabillity.cs|管理角色武器和装备的耐久度。|
|Utils/Library/Common.Skills.cs|处理角色技能的相关操作。|
|Utils/Library/Common.Internal.cs|提供一些内部方法，处理角色相关功能。|
|Utils/Library/Mathemetics.Vector.cs|处理向量和距离计算的数学工具类。|


### Shared

| 文件 | 功能 |
| --- | --- |
| Shared/Saga.Shared.Definitions/Saga.Shared.Definitions.csproj | 定义项目的属性和引用 |
| Shared/Saga.Shared/Saga.Shared.NetworkCore.csproj | 构建网络通信功能的库项目 |
| Shared/Saga.Shared.Definitions/Resource.resx | 定义共享资源 |
| Shared/Saga.Shared.Definitions/IPlugin.cs | 定义插件接口 |
| Shared/Saga.Shared.Definitions/ConsoleReader.cs | 用于读取控制台输入并执行相应命令 |
| Shared/Saga.Shared.Definitions/IHostPlugin.cs | 定义宿主插件的契约 |
| Shared/Saga.Shared.Definitions/ErrorLog.cs | 创建错误日志文件 |
| Shared/Saga.Shared.Definitions/Resource.Designer.cs | 强类型资源类，用于查找本地化字符串 |
| Shared/Saga.Shared.Definitions/XsltXmlWriter.cs | 用于在XML文档中添加处理指令 |
| Shared/Saga.Shared.Definitions/Core/ConsoleUtils.cs | 控制台交互和数组解析的工具方法 |
| Shared/Saga.Shared.Definitions/Core/HostContext.cs | 管理程序的上下文状态和事件 |
| Shared/Saga.Shared.Definitions/Core/ManagerBase.cs | 基础的管理器类，提供加载和初始化方法 |
| Shared/Saga.Shared.Definitions/Core/FactoryBase.cs | 抽象的工厂类，提供流内容解析和虚拟方法 |
| Shared/Saga.Shared.Definitions/Core/ConsoleAttribute.cs | 定义控制台命令的属性 |
| Shared/Saga.Shared.Definitions/Core/CoreService.cs | 提供类型查找和实例化的工具方法 |
| Shared/Saga.Shared.Definitions/Configuration/ManagerProviderBaseConfiguration.cs | 配置管理器提供者基类的属性 |
| --- | --- |
| `Shared/Saga.Shared.Definitions/Remoting/ISessionManager.cs` | 定义了会话管理器接口，用于请求和释放会话。 |
| `Shared/Saga.Shared.Definitions/Remoting/IZoneManager.cs` | 定义了区域管理器接口，用于订阅和查询区域相关信息。 |
| `Shared/Saga.Shared.Definitions/Remoting/IServerManager.cs` | 定义了服务器管理器接口，用于订阅和取消订阅服务器信息。 |
| `Shared/Saga.Shared.Definitions/Properties/AssemblyInfo.cs` | 包含程序集的元数据信息，如标题、描述、版本等。 |
| `Shared/Saga.Shared/Managers/Manager.cs` | 定义了一个基本的管理器类，用于处理连接和操作连接相关的功能。 |
| `Shared/Saga.Shared/Managers/EncryptedManager.cs` | 定义了一个加密管理器类，用于处理加密客户端的连接和数据传输。 |
| `Shared/Saga.Shared/Network/PacketBuilder.cs` | 提供了一些静态方法用于数据包的生成和解析。 |
| `Shared/Saga.Shared/Network/PacketContains.cs` | 定义了一个枚举，用于指示数据包的特点（大小、ID等）。 |
| `Shared/Saga.Shared/Network/Packets/Packet.cs` | 定义了数据包的结构，包括数据和一些转换方法。 |
| `Shared/Saga.Shared/Network/Packets/RelayPacket.cs` | 定义了一个中继数据包类，用于处理网络数据包的传输和处理。 |
| `Shared/Saga.Shared/Cryptography/Crypto.cs` | 提供了加密解密和密钥生成相关的方法。 |
| `Shared/Saga.Shared/Properties/AssemblyInfo.cs` | 包含程序集的元数据信息，如标题、描述、版本等。 |
| `Shared/Saga.Shared/Conversions/Conversions.cs` | 提供了字节和十六进制字符串之间的转换方法。 |
| `Shared/Saga.Shared/Clients/Client.cs` | 定义了一个基本的客户端类，用于处理连接和数据传输。 |
| `Shared/Saga.Shared/Clients/EncryptedClient.cs` | 定义了一个加密客户端类，用于处理加密连接和数据传输。 |
| `Shared/Saga.Shared/Encoding/Encoding.cs` | 提供了一些方法用于解析编码的字节数组。 |




### Tools


| 文件路径 | 功能描述 |
| ------- | ------- |
| Tools/Build.Documentation.proj                    | 构建项目文档                                                  |
| Tools/Saga.Tools.Tasks/test.xml | 存储客户端请求数据包信息的XML文件 |
| Tools/Pre-compiled/MSBuild.Community.Tasks.xml | MSBuild.Community.Tasks库的预编译文件 |
| Tools/Saga.Tools.DBInstaller/Saga.Tools.DBInstaller.csproj | 数据库安装程序的C#项目文件 |
| Tools/Saga.Tools.QuestIndexer/Saga.Tools.QuestIndexer.csproj | 任务索引工具的C#项目文件 |
| Tools/Saga.Tools.QuestExtractor/Saga.Tools.QuestExtractor.csproj | 任务提取工具的C#项目文件 |
| Tools/Saga.Tools.TableRestruction/Saga.Tools.TableRestruction.csproj | 表重构工具的C#项目文件 |
| Tools/Saga.Tools.Tasks/Saga.Tools.Tasks.csproj | 任务工具的C#项目文件 |
| Tools/Saga.Tools.DBEquipement/Saga.Tools.DBEquipement.csproj | 数据库装备工具的C#项目文件 |
| Tools/Saga.Tools.sln | 包含多个项目的Visual Studio解决方案文件 |
| Tools/Saga.Tools.DBInstaller/Installation.lua | 数据库安装脚本 |
| Tools/Saga.Tools.DBInstaller/bin/Debug/Installation.lua | 数据库安装脚本的调试版本 |
| Tools/Saga.Tools.DBEquipement/Form2.resx | 程序界面中的一个资源文件 |
| Tools/Saga.Tools.DBEquipement/Form5.resx | 程序界面中的一个资源文件 |
| Tools/Saga.Tools.DBEquipement/Form3.resx | 程序界面中的一个资源文件 |
| Tools/Saga.Tools.DBEquipement/Form4.resx | 程序界面中的一个资源文件 |
| Tools/Saga.Tools.DBEquipement/Form1.resx | 程序界面中的一个资源文件 |
| Tools/Saga.Tools.DBEquipement/Properties/Resources.resx                                      | 存储和管理程序中使用的各种资源，如字符串、颜色、图片等         |
| Tools/Saga.Documentation/techdoc.commandline.map.xhtml                       | 描述SAGA Map服务器的命令行接口的文档                           |
| Tools/Saga.Documentation/techdoc.warper.xhtml                                | 用于配置NPC功能'WarperConversation'的NPC的warp位置              |
| Tools/Saga.Documentation/eula.xhtml                                          | 包含软件许可协议，规定了使用Saga软件的条款和条件                |
| Tools/Saga.Documentation/techdoc.shop.xhtml                                  | 描述NPC商店对话的文件格式和使用方法                             |
| Tools/Saga.Documentation/toc.techdoc.xhtml                                   | 列出了技术文档中的主要内容和文件路径                             |
| Tools/Saga.Documentation/techdoc.guides.xhtml                                | 提供了有关特定功能的技术文档，包括创建NPC、配置warper和商店等功能 |
| Tools/Saga.Documentation/techdoc.scripting.squests.xhtml                     | 描述了Lua脚本函数用于任务系统的使用和示例                       |
| Tools/Saga.Documentation/techdoc.guide_to_create_a_npc.xhtml                 | 介绍如何创建一个自定义NPC和相关的NPC函数                         |
| Tools/Saga.Documentation/Introduction.xhtml                                 | 简要介绍Saga项目以及其在Ragnarok Online 2服务器项目中的应用       |
| Tools/Saga.Documentation/techdoc.commandline.auth.xhtml                      | 描述命令行身份验证服务器的命令行接口的文档                       |
| Tools/Saga.Documentation/techdoc.skill.xhtml                                 | 技能系统的参考文档，包含技能矩阵和相关计算函数                  |
| Tools/Saga.Documentation/techdoc.gmcommands.xhtml                            | 游戏管理指令的参考文档                                         |
| Tools/Saga.Documentation/Features.xhtml                                      | 描述游戏工具的功能特点                                         |
| Tools/Saga.Documentation/techdoc.scripting.quests.xhtml                      | 记录了任务相关的函数和示例代码                                 |
| Tools/Saga.Documentation/techdoc.loot.xhtml                                  | 描述游戏中的战利品收集，包含战利品项和drop率                        |
| Tools/Saga.Documentation/techdoc.guide.quest.xhtml                        | 任务脚本技术指南文档                                         |
| Tools/Saga.Documentation/Todo.xhtml                                      | 记录待办任务列表的文档                                       |
| Tools/Saga.Documentation/Npc scripting.xhtml                            | NPC脚本文档                                                  |
| Tools/Saga.Documentation/Changelog.xhtml                               | 记录文件更改历史的文档                                        |
| Tools/Saga.Documentation/techdoc.bookstore.xhtml                       | 书店文件格式和配置文档                                        |
| Tools/Saga.Documentation/techdoc.trader.xhtml                           | 交易者配置信息文档                                            |
| Tools/Saga.Tools.Tasks/Debug.proj                                     | Saga.Tools.Tasks项目的Debug版本构建项目                        |
| Tools/Saga.Tools.Tasks/bin/Debug/Debug.proj                       | Debug版本构建项目                                              |
| Tools/Saga.Tools.DBInstaller/Saga.Tools.DBInstaller/Program.cs   | Saga.Tools.DBInstaller项目的源代码文件                         |
| Tools/Saga.Tools.DBInstaller/Properties/AssemblyInfo.cs | Saga.Tools.DBInstaller项目的程序集属性文件                       |
| Tools/Saga.Tools.QuestIndexer/Program.cs      | Saga.Tools.QuestIndexer工具程序，用于任务索引                  |
| Tools/Saga.Tools.QuestIndexer/Properties/AssemblyInfo.cs  | Saga.Tools.QuestIndexer项目的程序集属性文件                    |
| Tools/Saga.Tools.QuestExtractor/Program.cs   | Saga.Tools.QuestExtractor工具程序，用于任务信息提取             |
| Tools/Saga.Tools.QuestExtractor/Properties/AssemblyInfo.cs | Saga.Tools.QuestExtractor项目的程序集属性文件                  |
| Tools/Saga.Tools.TableRestruction/Program.cs | 表重构工具程序                                                |
| --- | --- |
| Tools/Saga.Tools.TableRestruction/Properties/AssemblyInfo.cs | 定义程序集的标题、描述、版本等属性信息 |
| Tools/Saga.Tools.Tasks/PacketDocumentation.cs | 生成数据包文档的任务 |
| Tools/Saga.Tools.Tasks/Form5.Designer.cs | 窗体设计文件，包含生成数据包文档的界面 |
| Tools/Saga.Tools.DBEquipement/Form1.Designer.cs | 窗体设计文件，用于任务管理和NPC功能配置 |
| Tools/Saga.Tools.DBEquipement/Form3.Designer.cs | 窗体设计文件，用于商店设计和资源管理 |
| Tools/Saga.Tools.DBEquipement/Form3.cs | 窗体类文件，实现商店设计和资源管理的相关功能 |
| Tools/Saga.Tools.DBEquipement/Form2.Designer.cs | 窗体设计文件，用于任务管理和NPC功能配置 |
| Tools/Saga.Tools.DBEquipement/Form2.cs | 窗体类文件，实现任务管理和NPC功能配置的相关功能 |
| Tools/Saga.Tools.DBEquipement/Form4.Designer.cs | 窗体设计文件，用于数据库操作 |
| Tools/Saga.Tools.DBEquipement/Form5.cs | 窗体类文件，实现生成数据包文档的相关功能 |
| Tools/Saga.Tools.DBEquipement/Form1.cs | 窗体类文件，实现任务管理和NPC功能配置的相关功能 |
| Tools/Saga.Tools.DBEquipement/Form4.cs | 窗体类文件，实现数据库操作的相关功能 |
| Tools/Saga.Tools.DBEquipement/Program.cs | 包含主要的程序入口点 |
| Tools/Saga.Tools.DBEquipement/Properties/AssemblyInfo.cs | 定义程序集的属性，如版本和版权信息 |
| Tools/Saga.Tools.DBEquipement/Properties/Resources.Designer.cs | 强类型资源类，用于访问本地化资源 |
| Tools/Saga.Tools.DBEquipement/Properties/Settings.Designer.cs               | 存储应用程序的设置信息                     |
