## FullGC预警
为了减少FullGC "stop the world"对业务造成的影响(full gc期间服务停止响应, 造成调用方超时), 需采取措施对将要进行FullGC的服务节点做预警.

`通过监控年老代的大小, 赶在jvm垃圾收集器做full gc前下线服务节点(但需确保服务集群内起码还有1个以上的可用节点), 
然后主动发起一次full gc操作. 操作完毕后重新上线服务节点.`

[GcRadar方案](https://github.com/dapeng-soa/dapeng-soa/wiki/GcRadar)
相关参考见:[GC notification](https://stackoverflow.com/questions/2057792/garbage-collection-notification) 

## 服务依赖分析
- [ ] 通过jar包分析
- [X] 自动下载jar包
- [ ] 跟文档站点结合

## 服务日志跟踪
- [X] lastInvocationInfo
- [X] 服务调用时间统计
- [X] TransactionContext接口跟实现分离
- [X] MDC机制
- [X] 通过filter来记录日志
- [X] fluent Bit, fluentTd
- [ ] sessionTid采用Long类型

## 命令行工具
- [X] 方法命名(包括大小写)
- [X] 参数设计
- [X] tab动态补全

## 生产部署
- [X] 容器优雅关闭
- [ ] 服务免镜像部署
- [ ] 验证异步getMetaData方法不会堆内存溢出

## others
- [ ] 跨线程的threadLocal传递(https://github.com/alibaba/transmittable-thread-local)
- [ ] 压测, nginx+apiGateWay+HelloService, 
- [ ] service mesh, 搞清楚service mesh的概念, dapeng的service mesh方案:(https://mp.weixin.qq.com/s/VOYPWc2GFDQn0OfqI6PGBg) (https://mp.weixin.qq.com/s/JvyseN36yg06A298SjLJ5w, 另外还可以参考dubbo的service mesh参考实现)
- [ ] jvm-sandbox研究(https://github.com/alibaba/jvm-sandbox)
- [ ] apm(skywalking)对性能的影响