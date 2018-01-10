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