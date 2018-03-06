## 配置途径及其优先级
所有可配置项,皆有多种途径进行配置.默认配置途径以及优先级从大到小分别为:
1. Invocation中设置值, 每次服务调用可以设置不同值
2. Option中设置值(命令行启动参数或者环境变量)
3. 配置中心配置值
4. IDL中配置值
4. 默认值

## 超时处理
Invocation可设置客户端超时时间, 需在 
- [ ] [客户端超时配置](#)

  1、超时时间从zookeeper配置获取（路径：/soa/config/service/serviceKey,data:clientTimeout=10000;serverTimeout=10000; ）

  2、没有的话从环境变量拿

  3、都拿不到才拿默认值
- [ ] [服务端超时配置](#)
 
  1、同步：收到请求的时候打一个时间戳，处理请求的时候判断是否已超时，超时就不要处理了。
  RESP result = (RESP) syncFunction.apply(iface, args); 

  2、异步：与客户端一样，使用队列和定时器

  3、获取超时时间的方式和客户端一致

## 负载均衡策略配置
该配置项为客户端专用配置, 支持Option/zk/默认值.
`soa.client.loadbalance`

配置值有:`Random`/`RoundRobin`/`LeastActive`/`ConsistentHash`

```
访问控制: 黑白名单
服务降级/熔断
流量控制: 异步客户端强制休眠, 服务端多维度RateLimit([redis](https://redis.io/commands/INCR#pattern-rate-limiter)),[Guava Rate Limit](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/util/concurrent/RateLimiter.html)
服务调用跟踪/服务染色
部署管理:
```