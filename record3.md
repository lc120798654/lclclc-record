lvm
inode
rpc
jwt
oauth2
sso
oidc
ut
问题定位：查看链接数量anp，sar命令查看进入流量，查看文件句柄占用 lsof -n
日志 content track tps debug开关 Debug
遇到问题 广播风暴 多个节点清理clientinfo
报错redis client output buffer limit输出缓冲区占满 清理缓存事件
死锁 非主键索引 update 导致死锁 定位 show engine innodb xx latest dete xxx
定时任务从redis读取设备状态直接更新数据库
解决 8个线程，每个线程消费一个分区队列，clientid哈希到固定分区，同一设备的状态更新永远串行，不可能出现两个线程竞争同一行
设备状态两个来源，一个实时触发，一个定时同步，定时任务是周期性全量设备读一遍session，并与数据库里的状态做对比
收敛到单一入口
设备频繁上下线 4种显示 remove by client disconnect 收到dissconnect req报文
channel exception connection closed 心跳已超期 tcp链路已关闭
channel no heartbeat connection reset by peer 心跳已超期，tcp链路还未关闭
channel exception connection reset by peer
心跳周期还没到，向设备推送发现链路不可用
抓包 设备测抓包 心跳时间设置为10s，但抓包发现设备测ping request发送间隔为30s，因此ping response的时间肯定超过10s，导致设备测判断心跳超时，发起disconnect请求
ping request和disconnect req同时发出，且间隔30s，说明tcp报文发送队列阻塞了
设备测还不停重发disconnect，证明没有收到discoonect ack，平台打印connection closed，证明没有收到dis req，证明有丢包
所以存在阻塞和丢包
排查设备测问题，网络存在阻塞，设备测socket没有释放，tcp链接堆积 心跳无法正常接收
打印第二种日志

设备连接失败 平台没有日志
设备测抓包，发现发送连接报文后，存在tcp重传
服务端抓包，mqtt.msgtype 1，mqtt.clientid 设备客户端id过滤，没有发现设备的连接报文

订阅关系丢失 平台没有日志
通过抓包看：
设备测 发送了订阅请求 未收到响应
服务测 收到了订阅请求，未发出响应
因此是服务端问题
自己复现不出来，客户的测试程序可复现，
发现原因，一个hashmap，两个topic，
addsubscription
key是subtopic
value是set
判断如果没有这个subtopic key
添加一个空set
然后读取set并add
导致并发问题，两个线程同时进入后，一个set放入空clientid进入set，另一个又放，导致丢失
修改 改为putifabsent原子操作

track日志显示下线原因 
mqs满 redis慢 性能不够 一个消息太大

自定义分片算法
mysql主键非公用
串行更新设备在线状态
Sharding sphere不支持dm
唯一索引失效
count语句优化
事务，数据源绑定

moqutte
pf4j 插件热部署
antlr


mqtt broker 消息背压系统 8优先级队列，字节级信号量，工作窃取，磁盘溢出，iot。broker在设备消息洪峰时如何防止ack延迟导致的雪崩，控制信息和数据消息混在一起，容易导致优先级反转

分布式mqtt会话管理
同一设备在多节点broker集群下并发连接时如何保持会话状态一致性

db redis删除日志墓碑清理 db删除了记录，redis中的缓存怎么保证最终清理，不用keyspace notifacation，用墓碑加水位线定时任务
强制下线与broker节点清理
命令下发与幂等控制

如何在不停服的前提下实现分表扩容且零数据迁移，不同主键策略 自增序列 snowflake uuid对分片算法选型有什么硬约束

spring多数据源场景下，transactional为什么只能覆盖一个数据源，跨数据源原子性有哪些方案，各自的性能与一致性trade off
如何设计一个无状态的计算层，将所有状态外部化到redis，外部化后的故障恢复，如何保证不误判，不丢数据
零停机从旧存储集群迁移到新集群的通用方法论是什么，双读双👟阶段如何处理不一致，切换瞬间如何不丢数据

redis分布式锁的各类实现，各自的安全窗口是什么，redlock争论核定在哪，fencing token如何解决

kafka消费者在重平衡和进程重启时如何保证消息不丢不重，外部offset存储加seek精确回放 vs kafka事务 exactly once 各自的适用场景和局限

如何通过单向消息队列实现请求 响应模式， correlationid 回调表 超时兜底的设计有哪些边界问题

生产级背压如何设计，多维度限流tps bps in flight动态阈值时延保护 与reactive streams背压模型相比trade off 背压如何传导到上游 拒绝新连接

多级缓存 本地 redis db的一致性如何保证，pub sub失效，延迟双删 删除日志对账 canalbinlog监听 各自在什么场景下使用

长连接客户端，如mq producer 数据库连接池 发送失败后如何熔断自愈，手工实现熔断三态与resilience4j相比缺少什么，半开探活消息丢失如何避免误判

p0 分段hashl零迁移分片
多数据源事务隔离
状态外部化 无状态水平扩展，mqtt broker，会话订阅inflight 消息 离线消息 retained消息必须跨节点共享
零停机存储迁移，在线将数据从旧存储集群迁移到新集群，零停机，不丢数据，不双倍写压力
手写分布式锁 锁迁移
mq死信重放 offset精确回放，消息发往下游mq失败或下游过载时，不能丢消息，要暂存到死信 fallback topic，等下游回复后异步重放回原topic，且重放要精准，不丢不重
请求 响应异步rpc over mq
三级限流 动态背压
多级缓存 pubsub失效 对账
长连接客户端熔断自愈，如kafka producer
cas状态机 会话并发控制
多级优先级线程池 字节级背压，设备消息不能在io线程池里直接处理，必须丢到业务线程池，且不同消息优先级不同，控制面和数据面，消息洪水下光有队列容量不够，需全局字节数上限防oom

下游如kafka承受不住时，要在producer侧主动背压，而不是堆积内存或打死下游，且阈值需运行时可调



csbi树说明
openapi接口文档
安全加固指南
软件包及sha256值
依赖的云服务列表
开源列表清单
版本差异说明
二代统计

设备分组配额，规则引擎匹配支持设备分组，网关注册子设备支持指定设备分组
插件批量删除
资产导出
监听etcd，当link调整为0清理redis，产品topic，mqs调整为0清理mqs目的端
打印历史数据和消息轨迹开关
消息统计，es性能
lb的ip被锁定导致管理面无法访问数据面问题恢复
os升级支持特定版本欧拉升hce
下一代配额计算方式
首个site升级2.1.0，仿真环境升级，mqtt设备，698设备转发datahub性能测试，site功能测试
释放dcs资源等sop，曼谷局点容灾改造，servicecm的ccms出生证

大量不存在设备发送连接请求，导致大redis key
redis不间断重启，8至72小时
run Forver execute。command设置了300s等待时间，但是日志轮转超时，os kill命令又是sudu提权，同时没有异常捕获



升级支持去预置证书
hcso下一代部署对接支持ccms
8.5.1 8.6.0升级，适配版本号变化，去除无用工步，适配apic二代统计两种路径，支持升级下一代mqs
hcs hcso部署支持对接ark
下一代部署支持容灾
修改版本号自动化脚本
账号对接mo统一密码，账号密码改为执行脚本从机器配置获取
hcs升级场景支持dmk机机账号使用
适配下一代console包结构变化，console和servicecm前端包不强依赖版本
升级工序依赖时长优化
hce增加新升级路径
hcs和site共分支和dockerfile
云服务扣除配额接口增加enterprise project id参数
补丁升级未适配二代统计无cassandra
长路径8.5.1问题
服务验收，升级数据库失败，升级时长超长，告警分析
ark联架构师
拉通子服务去预置证书
补丁指导书，hcc factory模型，升级影响，server部分api文档录入
场景确认
升级前准备
软件包准备
软件包校验
插件包推送
参数配置
参数校验 turnkey agent安装
获取环境信息
软件包上传
软件包分发
软件包推送
升级前检查
统一备份
升级
注册api，ntp同步
注册下一代，刷新数据库
升级，创建版本号
redis zookerper，tomcat，
虚拟机节点加固

创建虚拟机
部署中间件，上传sql脚本
创建负载均衡，regionlb podlb
初始化数据库，上传sdr包
dns记录
获取各种地址和后缀
project id参数
consolelb
cmdb节点
创建虚机
对接ccms
创建承载租户，纳管承载租户
获取op承载租户信息
承载租户信息录入odk
获取承载租户admin用户组id
创建承载租户子账号
承载账号轮转
安装数据库
初始化中间件配置
上传sql脚本
上传创建consoleframework资源包
注册api 负载均衡 gslb
dns runtimeconf swr
consolelb
lb 2az gslb

获取子ca证书，从本地文件读取rsa子ca证书和秘钥
从节点获取证书参数，通过ssh从远程节点读取etcd相关证书文件，ca server key
处理etcd参数，从各服务的配置文件中读取，区分v2和v3，
发送自签名ca
追加子ca到旧证书
生成ark证书
pem。der jks。p12
99年

福建测试 10w网关，90w子设备
基线 100万设备，上行消息1万 tps
消息大小500b，目的端mqs topic
datahub 规则插件
698协议插件
this shard group writer has already been closed
pts压测平台
测试环境数据解析服务性能不足无法压测
两段
第二段，datahub回退消息，需要提供datahub的sdk
aof 设备影子存到cache中
公共redis迁移到link专属cluster中

配置 输入 迁移状态标志 新cluster redis中的几个key
所有broker节点协调切换redis客户端，先双写双读，再完全切
后台扫描旧redis全量key 加 读时出发懒迁移，将数据复制到新集群
instance state done doing 不存在

迁移期间写只写新集群
读，先查新集群，未命中查旧集群，命中旧集群则提交懒迁移任务
后台按key pattern全量扫描旧集群，覆盖不被读到的key
复制期间的增量写会丢

对个broker节点同时切换redis客户端模式
broker state 所有节点doing publish doin各节点收到后切during 标记自己done

pattern state 扫描级 所有pattern done publish done 各节点收到后切cluster 标记instance done doing done 持久化在redis，重启可恢复

迁移过程中redis客户端需要经历三种状态，如何在不修改调用方代码的情况下动态切换
strategy模式，切换时只需，调用方无感知
setnx先查旧redis保证语义 迁移任务加分布式锁防重复
为什么incr特殊处理
节点重启如何恢复，状态持久化在redis，迁移失败如何兜底，扫描循环重试，并发迁移如何防重，分布式锁加nx，锁迁移如何跨新旧，永久锁加转移
热切换volatile保持原子性

pubsub channel在旧redis
部分节点未就绪就切换会丢写，pubsub不可靠但60s兜底

incr decr的特殊处理逻辑 查新 操作旧 判断初始值 setnx或提交迁移
锁迁移的特殊逻辑 long，max。value标记 设永久 转移
list类型不迁移
redisfutureformigration的异步双读实现
scancommonredistask的50加key pattern 列表
具体的线程池大小 扫描4线程，迁移10线程
lettuce的clustertopologyrefreshoptions配置细节
siterebuildservice的节点重建恢复逻辑 相关但非迁移核心

topic路由规则 quick和commandresponse最高优先，topic codec 最低，其它normal
子设备管理topic
qos1在入队成功后立即回puback，防止设备重传，即使消息最终被磁盘溢出也先回ack

数据变化
消息入队时字节信号量减少，出队处理完释放
队列容量可动态调整，字节上限也可动态调整
磁盘文件生命周期 创建 写入 队列恢复后读取回灌 删除
核心规则边界
磁盘溢出仅对normal 加 特定topic 加开关开启，不是所有消息都报
过载拒绝连接需要两个条件同时满足 cachequeueexhausted 为ture 加enable connect refused 等于tru告警分三层，队列条数 字节总量，消息丢弃

异常处理，解码失败 锻断连加异步清理
队列满加不可磁盘溢出 丢弃加critical告警
磁盘文件损坏 删除跳过
回灌时设备已下线 跳过该消息
linkresizeableblockingrequey继承opensearch的sizeblockingqueue，加了readwritelock保护动态容量调整
linkadjustablesemaphore继承semaphore，加了reentrantlock保护setmaxpermits的didd计算和release reducemits操作
跨优先级窃取，getjobfromotherqueue，按level限制只能向上窃取，同级随机shuffle

主流程 设备mqtt报文 mqtthandler channelread 构造priorityjob算优先级加字节数 字节信号量tryacquire 按优先级offer到9个队列之一 线程池消费 可窃取高优先级队列 处理完release字节许可 业务处理鉴权插件转发 kafka
核心规则
心跳最高优先级，大消息大于100kb单独队列
字节级全局背压500mb semaphore tryacquire失败直接丢弃
队列满时Nirmal优先级 特定topic可磁盘溢出 默认管不
磁盘恢复需所有Nomal队列98百分之空闲
过载时 队列或字节大于60，拒绝新连接，需开关开启

核心状态
cachexxx 过载标志。true拒绝新连接
xx。剩余字节容量
各队列size capacity 队列使用率

技术亮点
多优先级队列加跨优先级任务窃取 9队列4优先级，低帮高
字节级背压 semapjore按消息字节数控制全局内存
磁盘溢出 自适应回灌 98空闲才恢复

最关键异常场景
字节缓存满 直接丢弃 critical告警
队列满 不可磁盘溢出 丢弃 
磁盘恢复时设备已下线 跳过

linkresizeableblockingqueue 继承自OpenSearch的sizeblockingqueue

publishmessage是priorityjob的可序列化版本，用于磁盘溢出
子设备验证有guava lodingcache 10条 1分钟过期
告警阈值可通过redis动态调整
ces指标每60秒上报一次
unregister专门处理连接清理 避免阻塞io线程
大消息阈值large data size 等于100kb
磁盘文件命名。publish msg yyyymmddhhmmsss txt


业务目的 无状态broker集群 加 redis 共享会话存储 管理设备连接生命周期
主流程 connect 认证 锁 踢旧连 写redis 计数加1 connack 恢复qos消息 disconnect 计数减1 推下线事件清理
核心规则 cleansession 决定持久化 两极计数 broker hash加全局计数器 心跳超时2.5倍keepalivebroker宕机靠state key ttl 加轮询恢复 redis分布式锁串行化
网关下线级联清理子设备
核心状态 active true在线f离线 cleansession brokersessionnum onlinenum brokerstate
技术点 无状态架构 加 redis 两极计数加故障恢复 分布式锁
最关键异常 broker宕机 ttl过期 其它broker轮询 cleanremotedevice推下线事件

知道即可
deplayqueue remove开销大 用独立线程异步移除
rectifdevicesessionnum只纠正高估方向
redis 异常时 isbrokeralive返回true避免误恢复
checkdevicesession 每天23点扫描redis纠偏
forcedisconncontext。去重防止重复下线事qos2 second phase持久化
packedid 1至65535循环 跳过 in flight的
在线数上报broker级online num brokerid

消息到达netty chnnel 时 创建一个message ttace。stream，分配全局唯一messageid
然后依次经过报文校验 入队 鉴权 分发处理，规则转发，每个环节加一个轨迹节点 最终异步序列化为json写入日志文件，查询测通过messgeid加clientid查
默认只采集失败的，可设置成功消息采样过滤
队列背压时丢弃消息记录dtype
异步非阻塞采集 compleablefuture asyncappender redis加caffeine两级缓存的动态调试开关，新旧索引兼容查询合并

消息数量 大小的时间序topic排名 设备排消息丢弃率和丢弃原因分类
产品维度应用维度的消息量汇总
全零过滤，对齐到5分钟边界
sharding size
clone then clear
均匀分布
定时任务合并channel级和clientid级指标写日志 

ccms 720分钟拉取凭证写入redis

流控 入口ratelimiter令牌桶 semaphore 控制缓存字节量，过载拒绝新连接 redis动态配置实现 队列满是丢消息 标记exhausted
转发 tps bps 并发发送数 三重限制
asyncrestclient
onbidyparttesived接受数据快 拼接遇到杠n或最后一个块时 调用submitprocesstask 提交给子类处理
每60秒检查learder