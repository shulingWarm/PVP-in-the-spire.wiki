Welcome to the PVP-in-the-spire wiki!

2024-3-16 新增了通信相关的api,以下为使用说明。

# 模块名称： PVP Mod API - Communication

简介： 此模块为PVP Mod提供的对外通信API，主要包含事件注册、事件发送以及能力（Power）映射注册等功能，允许开发者扩展和定制游戏中的玩家间交互行为。

类：Communication

## 方法一：

Java
public static boolean registerEvent(BaseEvent event)
功能描述：

用于向全局事件列表中注册自定义事件。
参数event是继承自BaseEvent的自定义事件实例，必须包含一个唯一的eventId字符串属性。
当事件ID不存在于当前事件记录表中时，将事件添加至全局事件映射表，并返回true表示添加成功；若事件ID已存在，则返回false。
## 方法二：

Java
public static void sendEvent(BaseEvent event)
功能描述：

用于通过网络发送已注册的自定义事件。
参数event是要发送的自定义事件实例，必须先通过registerEvent方法成功注册。
方法首先获取到与客户端连接的Socket服务器实例AutomaticSocketServer，然后通过数据输出流DataOutputStream将事件信息序列化并发送出去。
发送的信息包括：事件类型标识（FightProtocol.CUSTOM_EVENT）、事件ID以及事件的具体内容（通过调用event.encode(stream)实现）。
若发生IO异常，会打印堆栈信息。
## 方法三：

Java
public static boolean registerPowerMapping(String powerId, PowerCreate creator)
功能描述：

注册自定义能力（Power）与其创建器（Creator）之间的映射关系。
参数：
powerId：自定义能力的唯一标识字符串。
creator：实现PowerCreate接口的能力创建器对象，用于生成对应的自定义能力实例。
当powerId尚未存在于能力映射表中时，将映射关系添加至全局PowerCreate映射表，并返回true表示添加成功；若powerId已存在，则返回false。


## 总结：
此API主要用于PVP Mod中事件系统和自定义能力系统的扩展，允许开发者创建并发送自定义事件，同时也能注册自定义能力及其对应的创建器，以便在游戏中动态生成和应用这些自定义内容。

# 杀戮尖塔PVP MOD - 敌方状态信息获取与操作API

简介
此API是为杀戮尖塔（Slay the Spire）PVP模式MOD设计，提供了获取和修改敌方角色状态信息的功能，主要包括敌方所持遗物信息及当前战斗姿态。

类：MonsterStage
## getRelic(String relicId)

描述：通过遗物ID获取敌方当前持有的特定遗物对象实例。如果敌方没有该遗物或者ControlMoster实例为空，则返回null。

参数：

relicId：字符串类型，表示要查询的遗物ID。
返回值：

类型：AbstractRelic，返回指定ID的敌方遗物实例，若不存在则返回null。
## hasRelic(String relicId)

描述：判断敌方是否持有指定ID的遗物。如果ControlMoster实例为空，则直接返回false。

参数：

relicId：字符串类型，表示要查询的遗物ID。
返回值：

类型：布尔值，如果敌方持有该遗物则返回true，否则返回false。
## getStance()

描述：获取敌方当前的战斗姿态。如果ControlMoster实例为空，则返回null。

返回值：

类型：AbstractStance，返回敌方当前的姿态对象实例，若无法获取则返回null。
## changeStance(AbstractStance stance)

描述：更改敌方的战斗姿态。只有在ControlMoster实例非空时，才能成功调用并改变敌方的姿态。

参数：

stance：类型为AbstractStance的对象，表示要设置的新姿态。
无返回值。
