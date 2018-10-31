Dapeng-soa 通过[dapeng-mesh](https://github.com/dapeng-soa/dapeng-mesh) 实现service-mesh功能。 具体包括：
- [x] http-rest接入，性能跟dapeng 原生java/scala客户端相当
- [x] 高性能json<->Thrift binary转换引擎
- [x] 基于netty，全异步
- [x] 服务自动发现、智能路由、负载均衡

架构如下:
<p align="center">
<img src="https://github.com/dapeng-soa/documents/blob/master/images/dapeng-architecture.png" alt="dapeng-soa" title="dapeng-soa"/>
</p>