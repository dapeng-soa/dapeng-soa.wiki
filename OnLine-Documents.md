## Features

- [X] 充当集群内所有服务的http网关功能, 对外提供http rest接口
- [X] 支持集群内所有服务的文档查询以及在线测试
- [X] 方法页面,支持结构体浮窗显示
- [ ] 服务分类别查询
- [x] 服务分组
- [ ] 服务依赖依赖
- [ ] 服务关键度定义,默认为5,最高10,最低0
- [ ] 服务搜索,关键字定义

## Design
### 第一阶段 Http网关,全服务文档查询以及在线测试
#### 1. http rest接口
> url: http://ip:port/api/${service}/${version}/${method}[?soaHeaders]
payload:
```
{
 "header":{"callerFrom":"eva","operatorName":"xxx"},
 "body": {
    "payNotifyRequest": {
      "transactionId": "2017111702453",
      "orderNum": "2017111702453",
      "payType": "WECHAT"
    }
  }
```
其中, header字段既可以放在url中作为parameters传递,也可以放在payload中. 如果放在payload中, 那么header字段需要放在payload的第一个字段, 否则无效.
payload的body内容为服务方法的请求参数.
#### 2. 服务调用需提供签名以确保安全.
- 目前方案是，文档API查看与测试，采用登录机制,账号密码的形式鉴权。
- Api网关采用token鉴权机制，目前准备使用jwt的形式
#### 3. 从zk中获取所有服务的信息, 并拿到元数据, 清洗后展现.

#### 4. http网关负载均衡方案,通过nginx反向代理,实现负载均衡，api网关启动多个实例

### 第二阶段 线上/线下(包括下线,废弃的服务)管理
为支持服务分类别查询/线下服务管理等功能, 需要对服务的元数据以及状态信息入库.
服务信息包括:
服务名,版本号,元信息,状态(废弃/正常),类别