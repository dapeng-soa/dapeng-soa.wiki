Features

- [ ] [客户端超时配置](#)

  1、超时时间从环境变量拿

  2、没有的话从zookeeper配置获取（路径：/soa/config/service/serviceKey,data:clientTimeout=10000;serverTimeout=10000; ）

  3、都拿不到才拿默认值
- [ ] [服务端超时配置](#)
 
  1、同步：收到请求的时候打一个时间戳，处理请求的时候判断是否已超时，超时就不要处理了。
  RESP result = (RESP) syncFunction.apply(iface, args); 

  2、异步：与客户端一样，使用队列和定时器

  3、获取超时时间的方式和客户端一致

```
访问控制: 黑白名单
服务降级/熔断
流量控制: 异步客户端强制休眠, 服务端多维度RateLimit([redis](https://redis.io/commands/INCR#pattern-rate-limiter)),[Guava Rate Limit](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/util/concurrent/RateLimiter.html)
服务调用跟踪/服务染色
部署管理:
```