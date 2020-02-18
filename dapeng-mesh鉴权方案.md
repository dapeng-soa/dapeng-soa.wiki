Dapeng-mesh可通过配置项打开鉴权功能。

dapeng 通过http网关(也叫apiGateway，基于dapeng-mesh)对外暴露服务, 使得用户可以通过http rest的方式来请求服务. apiGateWay作为dapeng服务集群的入口门户之一,  需要通过一定规则拒绝非法用户的请求. 

我们拟定以下的方案作为apiGateWay的鉴权方案, 其基本原则为安全, 高效.



# apiGateWay 鉴权方案：

0. gateWay的两个 restful 接口在正式请求服务之前，都需要验证请求方的合法性

1. 针对不同的用户分配对应 apikey ,每个 apiKey 对应一个password，并对应一个或者多个 ip (支持掩码方式)，apikey由中台统一生成分发

2. apikey以及用户数据由 adminService 落地保存.

3. 由 adminService 提供接口查询 apiKey 是否有效并返回对应的 ips 和 password

4. (2018.0813) 调用端发起调用需多提供三个参数 apikey，timestamp(毫秒值)，secret2(apiKey+timestamp+password+parameter==>MD5(32位小写)) 发送到 gateway

5. 当调用者发起调用, gateway 获取调用者 apikey，timestamp，secret，parameter ，以及调用者 ip

6. 校验规则，使用apikey ，通过adminServie接口验证apiKey以及password并返回IP列表信息(避免频繁获取,长期缓存apikey信息，未命中则查询数据库)

```
  6.1. 将 apiKey+timestamp+password+parameter 进行 MD5 后与 secret 匹配验证,未通过返回错误信息(非法请求)

  6.2. secret校验通过后校验请求ip是否合法(是否在apiKey对应的ip规则之内),未通过则返回错误信息(非法请求)

  6.3. 校验时间戳的实效性,如果时间戳跟当前系统时间之差超出系统设定的限制(默认一分钟), 那么返回错误信息(请求超时)

  6.4. 对于特殊的apikey将配置不同的超时时间(如pos机)
```



### apikey_info存储对应ip段信息(单个ip,多个ip,二进制掩码), ips默认为*

id |	api_key	| password |	biz |	notes	| ips 
--- | --- | --- | --- |--- | --- |--|
0	| php-biz |php|	PHP	| | 172.16.16.222
1	| wms-biz	| wms | 供应链 | | 172.16.16.111,172.16.16.222
2	| test1	 | test |	测试 | |	172.16.16.1/24
3	| test2	 | test2 |	测试	| | *

### ip规则详细：

- 单个ip：调用方ip必须与此ip完全匹配

- 多个ip：调用方ip必须为其中一个

- 二进制掩码：matchIpWithMask匹配子网掩码下Ip的合法性

- `*` :默认，放过所有Ip访问



# adminService服务接口
```
struct GetApiInfoRequest{
  string apiKey,
  string timestamp,
  string secret,
  string invokeIp,
  string parameter
}
```
```
void checkGateWayAuth(1:admin_request.CheckGateWayAuthRequest request)
```
```
增加鉴权后调用方式规划(已升级：见20180813_V2鉴权调用方式改版)
method: post
Content-Type：application/x-www-form-urlencoded

第一种：参数如下例：
http://gateway.xxx.cn/api/{apikey}
参数：
serviceName = com.xxx.api.supplier.service.SupplierService 
version = 1.0.0
methodName = listSupplier
parameter = {"body":{"request":{"pageRequest":{"start":0,"limit":10}}}}
timestamp=1525946628000
secret=d41d8cd98f00b204e9800998ecf8427e(apikey+tmiestamp+password=>MD5)(小写)


第二种路由：参数如下例：
http://gateway.xxx.cn/api/{serviceName}/{version}/{methodName}/{apikey}
http://gateway.xxx.cn/api/com.xxx.api.supplier.service.SupplierService/1.0.0/listSupplier/php-biz
参数：
parameter = {"body":{"request":{"pageRequest":{"start":0,"limit":10}}}}
timestamp=1525946628000
secret=d41d8cd98f00b204e9800998ecf8427e(apikey+tmiestamp+password=>MD5)(小写)
```

## 20180813_V2鉴权调用方式改版

0.为什么改版？以前的调用方式可能存在篡改参数进行恶意调用的风险，所以现在将加强secret 的安全性，是必要升级

1.为了做老版本的兼容，将原来的 secret参数名改为 secret2(但是还是会暂时保留secret参数)

2.需要将parameter追加到 secret2 的MD5盐中，secret2=(apikey+tmiestamp+password+parameter=>MD5) （小写）

重要：：：

3.本版本兼容原有的 secret (apikey+tmiestamp+password=>MD5)请求方式，如果同时使用了secret和secret2只会验证secret2的有效性

```
method: post
Content-Type：application/x-www-form-urlencoded

第一种：参数如下例：
http://gateway.xxx.cn/api/{apikey}
参数：
serviceName = {serviceName}
version ={version}
methodName = {methodName}
parameter = {parameter}
timestamp=1525946628000
secret2=(apikey+tmiestamp+password+parameter=>MD5)(小写)


第二种路由：参数如下例：
http://gateway.xxx.cn/api/{serviceName}/{version}/{methodName}/{apikey}
参数：
parameter = {"body":{"request":{"pageRequest":{"start":0,"limit":10}}}}
timestamp=1525946628000
secret2=(apikey+tmiestamp+password+parameter=>MD5)(小写)

```

服务白名单配置清单(由服务提供者配置)
固定配置示例：

`service-whitelist.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
<service-whitelist>
    <service>com.xxx.api.order.service.OrderService2</service>
	<service>com.xxx.api.dictionary.service.OpenDictionaryService</service>
</service-whitelist>
```
2.v2

支持动态增减白名单，支持方式为zookeeper节点配置：

1.配置文件同步节点信息

2.可手动变更节点来增/减白名单
```
  soa
    |---whitelist
    	|----services
    		|---com.xxx.hello.service.HelloService
    		|---com.xxx.soa.idgen.service.IDService
```

规划

1.apikey过期时间(每月？，每周？，季度？)

2.apikey调用次数统计
