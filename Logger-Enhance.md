## 名词解释
```
web	service1	service2	service3	service4
 |________m1()
           |_______________m2()
           |                |_____________________________m4()
           |______________________________m3()
```
1. **服务会话session**: 如上图是一次完整的服务会话过程,由服务发起者(web)一次服务调用引发的一系列服务调用
2. **服务调用者**: 单次服务调用的调用端
3. **服务发起者**: 服务调用的最初发起者, 发起者也是调用者, 但是它调用的服务可能引发一连串的服务调用(也就是一次服务会话), 从而产生若干服务调用者. 一般是web层
4. **caller信息**:
  4.1 callerId: 服务全限定名, serviceName:method:version, web->URL, script, task
  4.2 callerUri: ip:port
  4.3 callerTid: 服务调用者的tid,一般指服务实现者的tid.
  4.4 callerTime: 服务调用耗时(包括网络开销)
5. sessionTid: 由服务发起者创建的全局唯一id, 通过InvocationContext传递,用于跟踪一次完整的服务调用过程. 当SessionTid为0时，服务实现端会使用当前创建的Tid作为sessionTid
6. callee信息, 通过InvocationContext的lastInfo返回: 
  6.1 calleeId: 服务全限定名, serviceName:method:version, web->URL, script, task
  6.2 calleeUri: ip:port
  6.3 calleeTid: 服务被调者的tid
  6.4 calleeTime, 服务提供方消耗时间(纯处理时间, 不包括网络开销)

## InvocationContext
调用者可以把一些定制的信息放到InvocationContext中, 以改变服务调用的行为.


## 日志格式


## 日志输出样例
### 正常服务调用

### 异常服务调用

## 丰富日志信息
- [X] 请求/响应日志不需要打印包体
- [X] 请求/响应日志前分别添加:Request:/Response:标志, Optional的没用信息不需要显示
- [X] 响应日志后添加耗时
- [X] 有助于排错的debug信息需要丰富一点

## 根据logback的规范, 定制自己的Appender
- [X] 通过JMX能动态配置日志级别
- [ ] 通过SoaHeader能提升某次服务调用的日志级别(可把动态级别放到ThreadLocal之类的地方-异步?)