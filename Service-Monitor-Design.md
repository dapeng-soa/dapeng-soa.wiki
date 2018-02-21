## 服务监控设计

### dapeng-filter 加载改造
- [x] 使用可控制 filter 列表的配置参数 `soa.filter.excludes `,`soa.filter.includes`
- [x] 两参数可通过zk/环境变量的方式提供
- [x] 通过ServiceLoader 动态加载 filters
```
soa.filter.excludes=com.github.dapeng.monitor.filter.ServiceProcessFilter
```
- 参数优先级
- (includes = empty  , excludes = empty) => dufault => load all
- (includes = [f1,f2,f3] , excludes = [f1,f2,f5]) => includes
- (includes = empty , excludes = [f1,f2,f5]) => (dufault - excludes)
- (includes = [f1,f2,f3] , excludes = empty) => includes

### 设计思路
- [x] 通过 monitor-filter 收集服务调用数据
- [x] 通过 Schedule 线程上报数据
- [x] 分钟对齐上报数据(分钟内收集,下个0秒上报)
- [X] 依赖 dapeng-counter 模块上送数据
- [ ] 数据落地两个方案：log 文件、influxdb 数据库.默认为日志存储
- [ ] 提供数据存储配置参数： `soa.monitor.logs.enable`（true=>dufault/false）
### 当前需要统计的数据
- [x] QPS
- [x] service 接口调用次数统计(包括成功/失败/总)，耗时统计
- [ ] 请求包/响应包大小
### 过滤规则
- [x] 元数据 `ctx.getAttribute("context")`
- [x] 每个请求进入进行过滤，在指定时间内统计服务的每个方法调用次数信息，并缓存本地变量。
- [x] 在到达上送时间调用计数服务接口上送数据,上送并清空缓存
- [x] 成功失败的次数根据返回的状态码过滤
- [x] 耗时统计（min,max,avg）,单次 filter 进入计时，结束时结算耗时 
- [ ] 流量大小(requestFlow,responseFlow) ,通过 context 获取每次请求响应包大小 (-)
### 数据存储
- [x] influxdb
- [ ] log文件
### 数据结构
```
/**
* 服务处理数据
**/
public class ServiceProcessData {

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