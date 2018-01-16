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


[TOC]

## 2. dapeng本身的优雅关闭方案
基本思路:
    1. 主程序注册ShutdownHook线程
    2. 在shutdownHook 线程中调用各个插件的 stop方法 (graceful stop method)

### 2.1. 各个Plugin的stop方法
#### 2.1.1. DapengContainer
```java
Runtime.getRuntime().addShutdownHook( new Thread( ()->{
            getPlugins().forEach(Plugin::stop);
            Thread.sleep(10*1000);//预留10秒,测试了一下，感觉30秒有点长
            shutdownSignal.countDown();
        } ) );
```

#### 2.1.2. SpringAppLoader (SpringContext.close() 已经实现了优雅退出，直接调用即可), 
[Spring application context shut down gracefully](https://docs.spring.io/spring/docs/3.0.x/spring-framework-reference/html/beans.html#beans-factory-shutdown)
```java
 public void stop() {
        springCtxs.forEach(context -> {
            try {
                LOGGER.info(" start to close SpringApplication.....");
                Method method = context.getClass().getMethod("close");
                method.invoke(context);
            } catch (NoSuchMethodException e) {
                LOGGER.info(" failed to get context close method.....");
            } catch (IllegalAccessException e) {
                LOGGER.info(e.getMessage());
            } catch (InvocationTargetException e) {
                LOGGER.info(e.getMessage());
            }
        });
    }
```

#### 2.1.3. 定时器TaskScheduledPlugin
```java
@Override
    public void stop() {
        try {
            if (scheduler.isInStandbyMode() || !scheduler.isStarted()) {
                LOGGER.info(" start to shutdown scheduler: " + scheduler.getSchedulerName());
                scheduler.shutdown();
            }
        } catch (SchedulerException e) {
            LOGGER.error(" Failed to shutdown scheduler: " + e.getMessage());
        }
    }
```

#### 2.1.4. ZookeeperPlugin
先卸载注册的服务，再关闭
```java
@Override
    public void stop() {
        container.getApplications().forEach(app -> {
            List<ServiceInfo> serviceInfos = app.getServiceInfos();
            serviceInfos.forEach(s -> unRegisterService(s.serviceName,s.version));
        });
        registryAgent.stop();
    }
```

#### 2.1.5. Netty
```java
 @Override
    public void stop() {
        workerGroup.shutdownGracefully();
        bossGroup.shutdownGracefully();
    }
```
#### 2.1.6. TransactionPlugin（实现同spring）
```java
public void stop() {
    if (context != null) {
         context.close();
    }
}
```
#### 2.1.7. ApiDocPlugin(测试站点)
```java
@Override
    public void stop() {
        try {
            server.stop();
        } catch (Exception e) {
            LOGGER.error(" Failed to stop api doc server:  " + e.getMessage());
        }

    }
```

