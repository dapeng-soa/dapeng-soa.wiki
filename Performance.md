## 冒烟测试
```
对16中组合进行冒烟测试. 单机单线程, 服务器跟客户端都部署在同一台机器.
结果看3个指标, A/B/C/D, 分别表示GC有没有问题/内存有没有发生泄漏
/调用10万次服务耗时(毫秒)/超时或者错误率
第一行代表服务端实现, 第一列代表客户端实现

```
### 服务正常返回
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync|Y/Y/34876/0|Y/Y/35674/0|Y/Y/52185/0|-|
java async|Y/Y/18009/0|Y/Y/20630/0|Y/Y/19258/27495|-|
scala sync|Y/Y/33463/0|Y/Y/33383/0|Y/Y/56963/0|-|
scala async|Y/Y/23938/0|Y/Y/24024/0|Y/Y/19769/38758|-|

>注意, 异步模式下, 客户端发完请求不代表服务端已经处理完所有请求. 这里只是客户端发完请求的时间

### 一定数量服务超时返回
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync||||-|
java async||||-|
scala sync||||-|
scala async||||-|

### 一定数量服务异常返回
-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync||||-|
java async||||-|
scala sync||||-|
scala async||||-|

## 稳定性测试方案
1. 使用dapeng-soa自带的demo工程(当然也可以通过sbt插件新建一个服务来测试), 其中待测试接口参数传入一个1kb的字符串.
2. 使用标准部署模式(docker)
3. 修改startup.sh, 打开gc日志以及netty内存泄露检测
> -Dio.netty.leakDetectionLevel=paranoid -verbose:gc  -XX:+PrintGCTimeStamps -XX:+PrintGCDetails -Xloggc:./gc-test.log
4. 服务启动, 然后通过客户端调用服务接口(持续10小时以上)

-|java sync|java async|scala sync|scala async|
----|----|----|----|----|
java sync|GC/MEMLEAK|-|-|-|
java async|-|-|-|-|
scala sync|-|-|-|-|
scala async|-|-|-|-|

## 客户端模式性能测试
TBD
## Rest模式(Json)性能测试
TBD