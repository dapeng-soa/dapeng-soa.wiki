## 服务监控设计
### 设计思路
- [ ] 使用可控制filter列表的配置参数`soa.filter.exclude `（不配置或为空则加载全部,可选的filter需要事先约定）
- [ ] 可获取zookeeper上的节点参数
- [ ] ServiceLoader 加载 Monitor-filter
```
public List<Filter> load(){
        ServiceLoader<Filter> filters = ServiceLoader.load(Filter.class, FilterLoader.class.getClassLoader());
        return Lists.newArrayList(filters);
}
````

- [ ] DapengContainer载入filter,注册filter
```

// filter and register
private static final String FILTER_EXCLUDE = System.getProperty("soa.filter.exclude", "no"); //todo?
...
for(Filter filter : new FilterLoader().load()){
    // todo filter
    registerFilter(filter);
}


// get
public List<Filter> getFilters() {
       return ImmutableList.copyOf(this.filters);
}
```
- [ ] 载入到SharedChain
```
new SharedChain(headFilter, container.getFilters(), dispatchFilter, 0)
```
- [ ] 主线程加载 filter 收集服务调用数据
- [ ] 异步线程上报数据(另起线程)
- [ ] 分钟对齐上报数据(分钟内收集,下个0秒上报)
- [ ] 调用计数接口上报数据
### 当前需要统计的数据
- QPS
- service接口调用次数统计，耗时统计
- 请求包/响应包大小统计
### 过滤规则

### 数据结构
```
/**
* QPS Stat
**/
struct QPSStat {

    /**
    * 时间间隔:单位秒
    **/
    1:i32 period,

    /**
    * 统计分析时间(时间戳)
    **/
    2:i64 analysisTime,

    /**
    * 服务器IP
    **/
    3:string serverIP,

    /**
    * 服务器端口
    **/
    4:i32 serverPort,

    /**
    * 调用次数
    **/
    5:i32 callCount,

    /**
    * 服务名称
    **/
    6:string serviceName,

    /**
    * 方法名称
    **/
    7:string methodName,

    /**
    * 版本号
    **/
    8:string versionName

}

/**
* 服务处理数据
**/
struct PlatformProcessData {

    /**
    * 时间间隔:单位秒
    **/
    1:i32 period,

    /**
    * 统计分析时间(时间戳)
    **/
    2:i64 analysisTime,

    /**
    * 服务名称
    **/
    3:string serviceName,

    /**
    * 方法名称
    **/
    4:string methodName,

    /**
    * 版本号
    **/
    5:string versionName,

    /**
    * 服务器IP
    **/
    6:string serverIP,

    /**
    * 服务器端口
    **/
    7:i32 serverPort,

    /**
    * 平台最小耗时(单位:毫秒)
    **/
    8:i64 pMinTime,

    /**
    * 平台最大耗时(单位:毫秒)
    **/
    9:i64 pMaxTime,

    /**
    * 平台平均耗时(单位:毫秒)
    **/
    10:i64 pAverageTime,

    /**
    * 平台总耗时(单位:毫秒)
    **/
    11:i64 pTotalTime,

    /**
    * 接口服务最小耗时(单位:毫秒)
    **/
    12:i64 iMinTime,

    /**
    * 接口服务最大耗时(单位:毫秒)
    **/
    13:i64 iMaxTime,

    /**
    * 接口服务平均耗时(单位:毫秒)
    **/
    14:i64 iAverageTime,

    /**
    * 接口服务总耗时(单位:毫秒)
    **/
    15:i64 iTotalTime,

    /**
    * 总调用次数
    **/
    16:i32 totalCalls,

    /**
    * 成功调用次数
    **/
    17:i32 succeedCalls,

    /**
    * 失败调用次数
    **/
    18:i32 failCalls,

    /**
    * 请求的流量(单位:字节)
    **/
    19:i32 requestFlow,

    /**
    * 响应的流量(单位:字节)
    **/
    20:i32 responseFlow

}
```