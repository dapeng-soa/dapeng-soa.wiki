## 配置管理
基本原则:`配置项保存到数据库中,然后手动发布(可加上审核流程)`
### 1 基本配置(/soa/config)（zk）
- 包括超时/负载均衡
- 指定服务名称进行配置
- 指定主机配置 ？
- 配置支持文本，支持单个配置属性配置

### 2 路由配置（zk）
- 规则支持文本，支持规则细分属性配置
- 指定服务名称进行配置

### 3 限流配置（zk）
- 规则支持文本，支持规则细分属性配置
- 指定服务名称进行配置

### 4 服务白名单设置（zk）
- 指定规则文本批量配置,单个配置
- 展示已有的白名单列表

### 5 apiKey管理（db）
- 针对现有apikey进行修改密码操作
- 分配apikey邮件发送
- 一键强制刷新apikey信息

### 6 日志级别调整
- 暂缓

### 7 服务环境变量的设置

### 8 公共中间件配置
- 数据库,MQ,zk..
- 监控数据采样/数据保留策略配置

## 服务监控（service）
- 监控信息(节点数量,请求数,任务队列堆积情况, 数据库连接池状态), 
- 状态信息(如果检查出错, 显示错误信息), 鼠标悬浮会显示更详细的监控信息
- 可根据服务名字来启动/停止/重启服务, 也可根据具体节点来启动/停止/重启服务.

### 服务屏蔽
- 在服务列表页, 一键屏蔽服务. 服务屏蔽可细化到节点(通过服务路由). 如果该服务所有

### 服务降级
- 在服务列表页, 一键触发服务降级. 服务降级只能通过服务名来操作(所有该服务的节点都将降级处理)

### 动态扩容

### 动态缩容


## 发布部署
- 单个服务发布
- 批量发布
- 指定tag发布回归

## 配置数据管理
- 配置导入导出文件
- 配置操作日志
- 配置版本管理/回滚
- 配置灰度发布

## 配置中心权限
- 增删改
- 修改
- 只读





===========================old============================
## 配置途径及其优先级
所有可配置项,皆有多种途径进行配置.默认配置途径以及优先级从大到小分别为:
1. Invocation中设置值, 每次服务调用可以设置不同值
2. Option中设置值(命令行启动参数或者环境变量)
3. 配置中心配置值
4. IDL中配置值
5. 默认值

`ZK数据结构`
```
/soa/config/services[global configs]
               |
                --->{serviceName}[service configs]
                         |
                          --->{host}:{port}:{version}[service configs for host]
```
> 其中,全局配置项放在/soa/config/services节点

> 具体服务的配置值放在/soa/config/services/{serviceName}

> 针对特定Host的服务的配置值放在/soa/config/services/{serviceName}/{host}:{port}:{version}

全局配置信息会写入到配置库中, 由配置中心监听zk的启动, 在zk启动的时候把配置信息写入到zk的全局配置节点中.

## 超时处理
### IDL超时设置
超时时间在IDL上可以配置到Service以及Method两个粒度. 优先采用Method的超时时间.
```
service DemoService {

  void method1()(timeout="10s")
	
}(timeout="800ms")
```
### ZK超时设置
这个值作为/soa/runtime/services/{serviceName}节点对应的data值.
> timeout/800ms,createSupplier:100ms,modifySupplier:200ms;

### Option超时设置
> soa.timeout=800ms,createSupplier:100ms,modifySupplier:200ms

OR
> soa.timeout=800ms

## 负载均衡策略配置
该配置项为客户端专用配置, 支持Option/zk/默认值.

配置值有:`Random`/`RoundRobin`/`LeastActive`/`ConsistentHash`

### IDL负载均衡设置
负载均衡策略在IDL上可以配置到Service以及Method两个粒度. 优先采用Method的策略.
```
service DemoService {

  void method1()(loadbalance="Random")
	
}(loadbalance="LeastActive")
```
### ZK负载均衡设置
这个值作为/soa/runtime/services/{serviceName}节点对应的data值.
> loadbalance/LeastActive,createSupplier:Random,modifySupplier:RoundRobin;

### Option负载均衡设置
> soa.loadbalance=LeastActive,createSupplier:Random,modifySupplier:RoundRobin

OR
> soa.loadbalance=LeastActive


## 路由策略
toBeDone
访问控制: 黑白名单