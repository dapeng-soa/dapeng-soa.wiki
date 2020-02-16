2.2.0 将为dapeng提供SpringBoot的集成功能。

# 如何使用 SpringBoot
示例项目：[dapeng-hello](https://github.com/dapeng-soa/dapeng-hello/tree/wzx-springboot)已经添加了springboot支持。

1. 在服务实现上标注 @DapengService
2. 在某个顶层服务包上添加如下的 SpringApp。
```java
@SpringBootApplication()
public class HelloServiceApp implements ApplicationContext {

    private static Logger LOG = LoggerFactory.getLogger(HelloServiceApp.class);

    public static void main(String[] args) {
        // TODO support launch as a standalone SpringBootApp
        SpringApplication.run(HelloServiceApp.class, args);
    }


    @Override
    public Map<String, SoaServiceDefinition> getServiceDefinitions() {
        try {
            ConfigurableApplicationContext ctx = SpringApplication.run(HelloServiceApp.class, new String[]{});
            return ctx.getBeansOfType(SoaServiceDefinition.class);
        }
        catch(Throwable ex){
            LOG.error("initialaize example application failed", ex);
            throw new RuntimeException("initialaize example application failed", ex);
        }
    }
}
```
这个类可以使用SpringBoot来进行启动初始化工作。可以在当前项目中使用其他的SpringBoot相关功能。

3.  在 META-INF/services/ 目前下添加 com.github.dapeng.core.ApplicationContext 文件：
```
com.dapeng.example.HelloServiceApp
```
这是一个Java Service Loader机制。

## 主要变更说明
1. dapeng-core 新增了 com.github.dapeng.core.ApplicationContext 类。这个类并不是单纯为SpringBoot而设，未来可以支持更多形式的Application，例如 OSGi 机制的。只需要在这个app下提供一个 ApplicationContext 机制即可。
2. Dapeng-container 新增了基于 ApplicationContext 的app启动方式。同时，将SpringXML也也作为一种类型的 ApplicationContext 进行处理。（ApplicationContext是SpringXML的更为一般化的一个接口，未来可支持其他 app 包形式）
3. Lifecycle 只支持在service级别。不再支持对普通的Spring Bean提供 LifecycleAware支持。
4. 重构了 maven run plugin，支持更好的包隔离机制。可以更好的实现开发模式和容器运行模式下的一致性。

