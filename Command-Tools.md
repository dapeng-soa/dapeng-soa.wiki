## 功能
list - 列出所有的命令以及简要说明

每个指令的-h参数, 显示详细使用说明


1、Command：modifyZkData  -设置某个zk节点的值
```
	Usage:
        modifyZkData -h
         or
	modifyZkData path data

	Params:
	path -设置的节点路径
	data -设置的节点数据

        Execptions:
        runtime节点不允许修改

	example:modifyZkData /soa/config/service/com.isuwang.soa.service.AdminService 
 timeout=10000:loadBalance=random
```

2、Command:getZkInfo  -获取某个zk节点的值

	Usage:
	getZkInfo  [-p path]

	Options:
	[-p path] -zookeeper节点路径

	example:getZkInfo -p /soa/config/service/com.isuwang.soa.service.AdminService

2、Command:runingInfo  -通过指定服务名，或服务名+版本号，获取对应的服务的容器ip和端口

	Usage:
	runingInfo [-n serviceName][-v version]

	Options:
	[-n serviceName] -服务名称
	[-v version]  -服务版本号

	example:runingInfo -n com.isuwang.soa.hello.service.HelloService -v 1.0.0

3、Command:metadata  -通过服务名和版本号，获取元信息

	Usage:
	metadata [-n serviceName][-v version]

	Options:
	[-n serviceName] -服务名称
	[-v version]  -服务版本号

	example:metadata -n com.isuwang.soa.hello.service.HelloService -v 1.0.0

4、Command:request  -通过json文件，请求对应服务，并打印结果

	Usage:
	request [-f fileName][-i ip][-p port]

	Options:
	[-f fileName]  请求的json文件
	[-i ip]  请求的服务ip
	[-p port]  请求的服务端口
	
	example:request -f request.json -i 192.168.0.1 -p 9092

5、Command:jsonExample -通过服务名/版本号/方法名，获取请求json的示例

	Usage:
	jsonExample [-n serviceName][-v version][-m methodName]

	Options:
	[-n serviceName]   请求的服务名
	[-v version]   版本号
	[-m methodName] 方法名称
	
	example:jsonExample -n com.isuwang.soa.hello.service.HelloService -v 1.0.0 -m sayHello

6、Command:getAllServices  -获取指定的zookeeper上所有运行的服务列表

	Usage:
	getAllServices

7、Command:genCode  -生成代码

	Usage:
	genCode [-lang language][-in inputDirectory][-out outputDirectory]

	Options:
	[-lang language] 生成代码语言，可选为scala、java
	[-in inputDirectory]  thrift文件目录
	[-out outputDirectory] 生成代码文件保存目录

	example:genCode -lang java -in D:\resources\thrift -out D:\code

8、Command:startup  -启动服务
9、Command:shutdown  -停止服务
		

