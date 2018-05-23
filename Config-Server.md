## 配置管理
基本原则:`配置项保存到数据库中,然后手动发布(可加上审核流程)`
### 1 基本配置(/soa/config)
`包括超时/负载均衡`

### 2 路由配置

### 3 限流配置

### 4 服务白名单设置

### 5 apiKey管理
- 分配，修改，刷新

### 6 日志级别调整

### 7 服务环境变量的设置

### 8 公共中间件配置
- 数据库,MQ,zk..
- 监控数据采样/数据保留策略配置

## 服务监控
### 1 服务监控启停
### 2 服务列表
### 3 服务状态
### 4 服务检查项状态

## 发布部署

## 配置数据管理
- 配置导入导出文件
- 配置操作日志
- 配置版本管理/回滚
- 配置灰度发布

## 配置中心权限
- 增删改
- 修改
- 只读

=======================================================================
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