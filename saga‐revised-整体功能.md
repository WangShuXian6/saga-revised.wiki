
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

