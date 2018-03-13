## 配置途径及其优先级
所有可配置项,皆有多种途径进行配置.默认配置途径以及优先级从大到小分别为:
1. Invocation中设置值, 每次服务调用可以设置不同值
2. Option中设置值(命令行启动参数或者环境变量)
3. 配置中心配置值
4. IDL中配置值
5. 默认值

`ZK数据结构`
```
/soa/runtime/services(global configs)
               |
                --->{serviceName}(service configs)
                         |
                          --->{host}:{port}:{version}
```
> 其中,全局配置项放在/soa/runtime/services节点

> 具体服务的配置值放在/soa/runtime/services/{serviceName}

## 超时处理
容器启动后, 会根据上述2,4的具体配置值以及优先级决定每个服务以及每个方法的超时值, 并上送至配置中心(zk). 此后, 超时值的变化通过配置中心来反映, 但优先采用Invocation设置的值.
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