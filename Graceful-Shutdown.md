## 1. docker启动脚本的改造
docker的所有停止容器进程的方式, 都需要跟容器内第一个进程相关. 需要改造一下, 让dapeng容器成为第一个进程.
[参考](https://www.ctl.io/developers/blog/post/gracefully-stopping-docker-containers)

## 2. dapeng本身的优雅关闭方案
例如, 需要设置状态, 不再接收新请求, 任务队列中的任务需要处理完等