
## 1. 服务基本信息:
- [ ] 容器版本号/服务版本
 
## 2. 业务线程池监控:
- [X] 线程池状态(shutdown/terminted)
- [X] 线程数(活动线程数/总线程数)
- [X] 任务状态(等待任务数/已完成任务数/总任务数)

## 3. 日志监控:
- [X] 日志级别获取
- [X] 日志级别修改

## 4. db监控(主要通过druid提供的监控能力):
- [X] 连接池状态:com.alibaba.druid:id=447144896,type=DruidDataSource
```
{
    CreateTime:"2018-03-23 00:04:21",
    ActiveCount:0,
    PoolingCount:1,
    CreateCount:152,
    DestroyCount:150,
    CloseCount:769083,
    ConnectCount:769084,
    Connections:[
        {ID:1317606594, ConnectTime:"2018-03-25 18:21:30", UseCount:13, LastActiveTime:"2018-03-25 18:26:01"}
    ]
}
```
- [X] com.alibaba.druid:type=DruidDataSourceStat, 更加详细的信息, 稍微静态一点, 有最后一次错误的情况

## 5. 堆内存监控
包括各个区的内存使用情况
- [X] 当前使用情况
```
[javax.management.openmbean.CompositeDataSupport(compositeType=javax.management.openmbean.CompositeType(name=java.lang.management.MemoryUsage,items=((itemName=committed,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=init,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=max,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=used,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)))),contents={committed=134217728, init=134217728, max=134217728, used=134204424})]
```

- [X] 峰值情况
``` [javax.management.openmbean.CompositeDataSupport(compositeType=javax.management.openmbean.CompositeType(name=java.lang.management.MemoryUsage,items=((itemName=committed,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=init,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=max,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=used,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)))),contents={committed=134217728, init=134217728, max=134217728, used=134217448})]

```