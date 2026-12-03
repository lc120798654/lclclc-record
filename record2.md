hsqldb
开启postgresql兼容语法模式
reflectiontestutils.setfield
atomicreference
volatile
wireshark
tps日志 转发mqs性能 publish时延等于link处理加mqs 
track日志 001 002 003等
经典问题 广播风暴 数据面重启 日志 redis client output buffer limit
非主键索引 update 导致死锁问题
show engine innodb status
看latest detected deadlock
一个超大消息 周期波动
mqs满，redis慢
性能不够
hcso hcs site 公有云
link核心，netty 队列 session
安全送检
福建测试过程
软件交付
代码仓中redis相关需求
运维经典问题
20.0切site
自定义插件
三种数据库特判
设备上下线
规则引擎
消息统计
三种数据库区别
消息轨迹
site dany交互
自评上的杂事
十统一
etcd切v3和clouddbmgmt

qwen3.7

类似moquette，核心相似点，都采用netty内置的mqttcode
mqttencoder
都采用processsor模式路由不同mqtt消息类型
都有session持久化机制关键差异
存储后端是redis
集群模式是redis共享状态 加 pubsub跨broker转发，qos2显式拒绝
多优先级队列线程模pf4插件框架
多模式让认证加redis存多级流控加溢出到文件，外加设备管理
规则引擎集成

容器健康检查增加检查租户网段联通性，适配访问下一代mqs，规则目的端不支持cce集群所在vpc的网段，适配获取ccms信息逻辑和上报ces逻辑
性能测试，容量基线，jmeter
下沉hcs 打包

规则引擎支持过滤数组内的字段，增加两个数组相关函数，增加快速响应设备数据上报topic，管理面提供统计消息能力

提出paas核心服务，dcs，dms，apig，aom，lts，cts，公有云交付自动化需求并推动服务落地，目前除lts外服务安装部署均已基本开发完成，服务对接部分完成，若上线后有助于交付效率提升
与交付人员进行paas服务交付自动化断点收集分析讨论，有助于交付效率提升
收集反馈paas服务特殊场景涉及情况，有助于交付断点公共解决方案的设计，提升交付效率
推动paas主力核心服务工序梳理，参与工序文档模板制定，有助于工序在线化和交付过程跟踪，交付自动化率梳理，提升交付效率
组织paas交付工序梳理模板评审会议，协调开发和交付人员对工序文档评审，保证工序文档完整性
根据paas交付工序模板录入reus平台 ，参与录入模型讨论，解决模型拉起工单转测验收相关问题，推动交付工序在线化，有助于交付断点可视化和交付过程跟踪，提升交付能力
协助测试，统一ks
出差匈牙利，土耳其研究所，提需求，落需求，依赖梳理，云服务挂树，edkm参数收集，痛点是什么，需求是什么
交付前准备，交付权限申请，服务版本提供，服务特性提供，云服务挂树，edkm参数收集，edkm依赖检查，申请账号 独立region

部署资源下发，下发管理面组件，数据库申请，注册镜像，注册dns，注册lb

服务安装
准备配置文件，数据库变更，防火墙打通，服务上线，开关配置，那关租户资源，对接gslb，对接servicecm，注册api，配置spm，创建vpcep规格，创建elb规格和授权

对接console页面 服务升级，region关联sevice，修改region关联service
新增本地endpoint，修改endpoint，修改stage

基本功能验证 创建实例验证

周边对接
对接拨测，sdr,lcs,cls,tsc,cmx,cma,ros,eps,tms,rms,cbc，堡垒机
服务调测 业务功能验收，可靠性测试验收，可选，新交付站点设计

转维验收 sre转维验收

送检分支提供，hcs安全问题回合公有云，送检环境部署，这一代和下一代实例创建，servicecm部署，c spider扫描分析，椒图扫描分析，全量api认证，横向越权，纵向越权，dos排查，审计日志，红线排查，扫描单和非扫描单，巫山框架，预稽核
c spider gsm rsas secvas
securecat
secbinarycheck商用工具排查
fumo redos jdbc ssrf lpehunter
icsl独立验证环境和现网核心region版本一致性检查报告
送检分支，现网分支，各自服务上次hcs代码回合至公有云时间
全量接口列表
管理面和数据面os加固
椒图平台
dockerscan
nmap
x ray
敏感信息排查
安全框架接入情况排查未接入是否自己实现
安全及隐私保护设计检
日志审源码日志排查
敏感信息
白盒
sudo提权
日志屏蔽框架
安全设计配置运维自检
通信矩阵
用户清单
架构安全威胁分析报告
服务交付说明隐私风险评估pia分析