## 服务监控设计
### 设计思路
- [x] 使用可控制filter列表的配置参数`soa.filter.excludes `,`soa.filter.includes`
```
soa.filter.excludes=com.github.dapeng.monitor.filter.QpsFilter,com.github.dapeng.monitor.filter.ServiceProcessFilter
```
- 两种参数的优先级
- (includes = empty  , excludes = empty) => dufault => load all
- (includes = [f1,f2,f3] , excludes = [f1,f2,f5]) => includes
- (includes = empty , excludes = [f1,f2,f5]) => (dufault - excludes)
- (includes = [f1,f2,f3] , excludes = empty) => includes

- [x] 两参数可通过zk/环境变量的方式提供
- [x] 通过ServiceLoader 动态加载 filters，load and register
```
// search container filters
        ServiceLoader<Filter> containerFilters = ServiceLoader.load(Filter.class, 
       FilterLoader.class.getClassLoader());
        for (Filter filter : containerFilters) {
            if (included(filter)) {
                container.registerFilter(filter);
                init(filter);
            }
        }

// search application filters
        applicationCls.forEach(applicationCl -> {
            ServiceLoader<Filter> filters = ServiceLoader.load(Filter.class, applicationCl);
            for (Filter filter : filters) {
                if (included(filter)) {
                    container.registerFilter(filter);
                    init(filter);
                }
            }
        });
````
- [ ] 通过monitor-filter收集服务调用数据
- [ ] 通过Schedule线程上报数据
- [ ] 分钟对齐上报数据(分钟内收集,下个0秒上报)
- [ ] 调用计数接口上报数据
### 当前需要统计的数据
- QPS
- service接口调用次数统计(包括成功/失败/总)，耗时统计
- 请求包/响应包大小统计
### 过滤规则
- 元数据`TransactionContext.Factory.getCurrentInstance()`
- 每个请求进入进行过滤，在指定时间内统计服务的每个方法调用次数信息，并缓存到本地变量。
- 在到达上送时间调用计数服务接口上送数据,上送并清空缓存
- 成功失败的次数根据返回的状态码过滤
- 耗时统计（min,max,avg）,单次filter进入计时，结束时结算耗时 
- 流量大小(requestFlow,responseFlow) ,通过context获取每次请求响应包大小 
### 数据结构
```
/**
* QPS Stat
**/
public class QPSStat {
  /**
     * 时间间隔:单位秒
     **/
    public Integer period;
    /**
     * 统计分析时间(时间戳)
     **/
    public Long analysisTime;
    /**
     * 服务器IP
     **/
    public String serverIP;
    /**
     * 服务器端口
     **/
    public Integer serverPort;

    /**
     * 调用次数
     **/
    public Integer callCount;
    /**
     * 服务名称
     **/
    public String serviceName;
 /**
     * 方法名称
     **/
    public String methodName;
/**
     * 版本号
     **/
    public String versionName;

}


/**
* 服务处理数据
**/
public class PlatformProcessData {

    /**
    * 时间间隔:单位秒
    **/
    public Integer period,

    /**
    * 统计分析时间(时间戳)
    **/
    public Long analysisTime,

    /**
    * 服务名称
    **/
    public String serviceName,

    /**
    * 方法名称
    **/
    public String methodName,

    /**
    * 版本号
    **/
    public String versionName,

    /**
    * 服务器IP
    **/
    public String serverIP,

    /**
    * 服务器端口
    **/
    public String serverPort,

    /**
    * 平台最小耗时(单位:毫秒)
    **/
    public Long pMinTime,

    /**
    * 平台最大耗时(单位:毫秒)
    **/
    public Long pMaxTime,

    /**
    * 平台平均耗时(单位:毫秒)
    **/
    public Long pAverageTime,

    /**
    * 平台总耗时(单位:毫秒)
    **/
    public Long pTotalTime,

    /**
    * 接口服务最小耗时(单位:毫秒)
    **/
    public Long iMinTime,

    /**
    * 接口服务最大耗时(单位:毫秒)
    **/
    public Long iMaxTime,

    /**
    * 接口服务平均耗时(单位:毫秒)
    **/
    public Long iAverageTime,

    /**
    * 接口服务总耗时(单位:毫秒)
    **/
    public Long iTotalTime,

    /**
    * 总调用次数
    **/
    public Integer totalCalls,

    /**
    * 成功调用次数
    **/
    public Integer succeedCalls,

    /**
    * 失败调用次数
    **/
    public Integer failCalls,

    /**
    * 请求的流量(单位:字节)
    **/
    public Integer requestFlow,

    /**
    * 响应的流量(单位:字节)
    **/
    public Integer responseFlow

}
```