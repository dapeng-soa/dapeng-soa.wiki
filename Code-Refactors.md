## 单例/工厂模式

## 可变的静态变量

#### 1.`com.github.dapeng.core.helper`下的`MasterHelper`类

```java
public static Map<String, Boolean> isMaster = new HashMap<>();
```
这里主要是判断服务是不是master，在`ZookeeperHelper`会使用到。

### dapeng-container
#### 1.



## mutable collections var 

#### 1.DapengApplication

```java
private final Map<String, Object> LOGER_MAP = new ConcurrentHashMap<>();
```
#### 2.DapengContainer

```java
private static final Logger LOGGER = LoggerFactory.getLogger(DapengContainer.class);
private static final String RUN_MODE = System.getProperty("soa.run.mode", "maven");
private List<AppListener> appListeners = new Vector<>();
private List<Application> applications = new Vector<>();
private List<Plugin> plugins = new ArrayList<>();
private Map<ProcessorKey, SoaServiceDefinition<?>> processors = new ConcurrentHashMap<>();
private Map<ProcessorKey, Application> applicationMap = new ConcurrentHashMap<>();
private final List<ClassLoader> applicationCls;
```

#### 3. ApiDocPlugin
```java
//没有使用的List()
List<Controller> controllers = new ArrayList<>();
```
#### 4.SpringAppLoader
```java
private List<Object> springCtxs = new ArrayList<>();
```
这个是为了优雅停机而做，还没有完成

#### 5.

















