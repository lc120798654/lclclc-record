还差 etcdv2 消息统计 ark 消息轨迹 clouddbmgmt 如何流控 多brokersession状态 设备连接 订阅 下发命令的大概流程 设备影子 协议插件

ark 调ark仲裁接口返回什么


接口 left right
返回 本端隔离 对端隔离 脑裂 推荐本az保留升主ok。位置
hcso缺乏什么能力

设备订阅 校验读权限
创建subscription对象 clientid topicfilter加 qos 存入内存和redis
返回suback
订阅xx时，立查询缓存未下发命令
通过pubsub通知其他节点跨broker订阅同步

上报触发将最新属性写入redis

消费，找到broker，检查订阅关系，下发

200000到100000不等

普通的10000