## 背景
服务在FullGc期间, jvm进程会停顿, 如果jvm分配的堆比较大的话, 一次FullGc造成的停顿时长可达数秒. 这个停顿时间对于时间敏感的服务来说是不可接受的. 本文旨在提供一个可行的方案以减少甚至完全消除FullGc停顿对服务造成的影响.
## Dapeng容器状态变换
Dapeng容器状态变换如下图:

![Container-Status-FSM](https://github.com/dapeng-soa/documents/blob/master/images/DP-Container-FSM.png)
> 1. 容器启动后, 依次启动netty, zk, spring(加载业务服务并注册到zk上)以及其他插件. 插件全部启动完毕后, 容器进入到Runnable就绪状态,这时可对外提供服务

> 2. 容器收到Kill信号之后,会执行优雅关闭的过程同时进入到Shutting状态, 这时候服务的注册信息首先从zk上摘除,netty插件执行优雅关闭,待服务处理完已经接收到的请求并返回响应给客户端后, netty正式关闭同时容器进入Down的状态, 容器进程结束.

> 3. 容器感知到FullGc即将发生(例如年老代占用内存超过90%)且该服务有多于1个以上的对等节点, 那么把容器状态置为Offline, 把自己在zk上的注册信息摘除, 同时确保收到的所有请求都已经处理完毕并返回到客户端后, 触发一次FullGc(通过System.gc()).

> 4. 在FullGc Notification回调中, 重新把状态设置为Runnable, 同时再次把本节点信息挂载到zk上

> 5. 容器在Offline状态下收到Kill信号的话, 也会执行优雅关闭的动作