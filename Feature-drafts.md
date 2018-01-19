1. 防雪崩(异步客户端情况下更为紧迫)
2. 注解式查询缓存(通过在某个查询方法上添加cache注解, 主动给该方法实现结果缓存)
3. 服务存活检测:每个服务都默认实现echo接口: def echo(hello:String):String = hello
4. [按需部署(Deploy on Demand)](https://github.com/dapeng-soa/dapeng-soa/wiki/Deploy-on-Demand)
5. 管理中心
  ```
  访问控制: 黑白名单
  服务降级/熔断
  流量控制: 异步客户端强制休眠, 服务端多维度RateLimit([redis](https://redis.io/commands/INCR#pattern-rate-limiter)),[Guava Rate Limit](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/util/concurrent/RateLimiter.html)
  服务调用跟踪/服务染色
  部署管理:
  ```
6. 监控中心
