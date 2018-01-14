## 1. 如何触发服务容器关闭
### 1.1 docker启动脚本的改造
docker的所有停止容器进程的方式, 都需要跟容器内第一个进程相关. 需要改造一下, 让dapeng容器成为第一个进程.
当前第一个进程是shell，可以在shell中捕获信号，再向 java 发送信号。[推荐这个修改脚本的方案]
[docker优雅停机](https://www.ctl.io/developers/blog/post/gracefully-stopping-docker-containers)
> [在bash中捕获信号](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_12_02.html)
```bash
java -args &
java_pid=$$

trap onSignalTerm TERM

function onSignalTerm(){
  kill -2 $java_pid
}

wait $java_pid
```

### 1.2 通过配置中心远程触发
dapeng提供一个watcher, 监控配置中心上停机名单信息变化. 当自己出现在名单列表上时, 触发dapeng优雅退出.

## 2. dapeng本身的优雅关闭方案
例如, 需要设置状态, 不再接收新请求, 任务队列中的任务需要处理完等
[Spring application context shut down gracefully](https://docs.spring.io/spring/docs/3.0.x/spring-framework-reference/html/beans.html#beans-factory-shutdown)