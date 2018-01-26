## 单例/工厂模式

## 可变的静态变量

#### 1.`com.github.dapeng.core.helper`下的`MasterHelper`类

```java
public static Map<String, Boolean> isMaster = new HashMap<>();
```
在`ZookeeperHelper`使用到了