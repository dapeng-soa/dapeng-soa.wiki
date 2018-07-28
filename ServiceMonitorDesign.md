## 服务监控的信息
一个dapeng容器提供的服务监控的信息如下:
```
 {
    "services": [
          {
               "service": "com.xx.xx.OrderService",
               "status": "Yellow", //如果是Yellow/Red, 需带上备注信息.
               "remarks": "三方接口xxx不可用"
          },
          {
               "service": "com.xx.xx.OrderScheduleService",
               "status": "Red", //如果是Yellow/Red, 需带上备注信息.
               "remarks": "定时任务xxx失败!"
          }
    ],
    "tasks": { //当前排队请求数/成功返回请求数/总请求数
        "waitingQueue": 10,
        "succeed": 1580,
        "total": 1590
    },
    "errors": { //当天系统异常/当天总异常
        "system": 2,
        "total": 10
    },
    "flows": { //当天最大流量/最小流量/平均流量(分钟为单位)
        "max": 3508,
        "min": 280,
        "mid": 1280
    },
    "gcInfos": "2048/0",     //minorGc, majorGc
 }
```

围绕这些信息, 我们提供两个视图进行展示, 包括
- 服务总览
>显示集群内所有服务的基本概况
- 服务详情
>显示某一特定服务的详细信息.

## 服务总览
总览显示为若干长条, 每个服务对应一长条, 每一长条分开三栏, 分别是:
### 1.服务名称
### 2.健康度
包括2个维度:
1. 容器维度:
从容器的角度看服务是否成功启动.
>有效节点数目 >= 2 (Green), 有效节点 == 1 (Yellow), 有效节点 == 0 (Red)

2. 业务维度:
从业务的角度看服务能否正常提供服务.

需要框架提供一个接口, 供业务上报业务健康度.
```
public interface DapengDoctor {
    /**
     * 上层业务汇报接口
     * @param serviceClass 服务实现类
     * @param status 状态
     * @param remark 具体的信息, 例如: 三方接口xxx不可用
     */
    void report(ServiceHealthStatus status, String remark, Class<?> serviceClass);

    /**
     * 返回服务的健康度
     * @return 见上面的Json
     */
    String diagnoseReport();
}

/**
 * 服务健康度枚举
 *
 * @author Ever
 * @date 2018/07/25
 */
public enum ServiceHealthStatus {
    /**
     * 良好
     */
    Green,
    /**
     * 一般, 业务还能进行, 但要引起注意
     */
    Yellow,
    /**
     * 业务主流程受阻
     */
    Red
}
```

### 3.繁忙度: 任务队列长度 <= 10(low); 任务队列长度: (10, 100](busy); 任务队列长度: (100,)(veryBusy) 

## 服务详情
服务详情展示服务返回来的全部信息.
除此之外, 还需嵌入influxdb以及grafana的相关预定义页面.