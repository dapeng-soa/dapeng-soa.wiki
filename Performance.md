## 冒烟测试
```
对16中组合进行冒烟测试. 单机单线程, 服务器跟客户端都部署在同一台机器.
结果看3个指标, A/B/C/D, 分别表示GC有没有问题/内存有没有发生泄漏
/调用10万次服务成功率(全部收到正确响应, 没有超时或者异常)
第一行代表服务端实现, 第一列代表客户端实现

```
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync|Y/Y/100%|Y/Y/100%|Y/Y/100%|Y/Y/100%|
java async|Y/Y/100%|Y/Y/100%|Y/Y/100%|Y/Y/100%|
scala sync|Y/Y/100%|Y/Y/100%|Y/Y/100%|Y/Y/100%|
scala async|Y/Y/100%|Y/Y/100%|Y/Y/100%|Y/Y/100%|
>以上测试是在服务端正常返回响应的情况下, 且业务处理时间模拟为2毫秒.

## 异常路径测试
要求走完[异常路径列表](https://github.com/dapeng-soa/dapeng-soa/wiki/ExceptionPaths)

## 稳定性测试方案
1. 使用[hello-demo](https://github.com/dapeng-soa/hello-demo)作为服务端(已实现4种服务,java同步/异步,scala同步/异步), [client-demo](https://github.com/dapeng-soa/client-demo)作为客户端, 其中待测试接口参数传入一个1kb的字符串.
2. 使用标准部署模式(docker)
3. 打开gc日志以及netty内存泄露检测
> -Dio.netty.leakDetectionLevel=paranoid -verbose:gc  -XX:+PrintGCTimeStamps -XX:+PrintGCDetails -Xloggc:./gc-test.log
4. 服务启动, 然后通过客户端调用服务接口(持续10小时以上), 发送速率为每秒10条,

### 服务端正常返回
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync|GC/MEMLEAK|-|-|-|
java async|-|-|-|-|
scala sync|-|-|-|-|
scala async|-|-|-|-|

### 一定数量服务超时返回
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync|||||
java async|||||
scala sync|||||
scala async|||||

### 一定数量服务异常返回
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync|||||
java async|||||
scala sync|||||
scala async|||||

## 客户端模式性能测试
初步测试表明, 框架的处理能力还是可以的.
在全异步条件下(客户端异步以及服务端异步),服务端每个请求模拟处理时间为2毫秒,20个业务线程的情况下, 单机能达到10000QPS, 且成功率达到100%, 达到设计目标, 且还有较大优化空间.

## 基于http的openApi性能测试
同步/异步混合测试, 各占比50%.
TBD