Features

- [ ] [客户端超时配置](#)

  1、超时时间从环境变量拿
  2、没有的话从zookeeper配置获取
  3、都拿不到才拿默认值
- [ ] [服务端超时配置](#)
 
  1、同步：RESP result = (RESP) syncFunction.apply(iface, args); 计算执行前后时间差，与timeout比较
  2、异步：与同步一样，使用队列和定时器