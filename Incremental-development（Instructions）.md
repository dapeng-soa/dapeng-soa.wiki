## 增量开发模式的使用

### 功能简介

&ensp;&ensp;在现阶段的开发模式下，开发人员在修改了项目源代码或者增加了新的功能接口后，开发人员需要重新手动对项目进行编译，重启JVM来启动服务。增量开发插件针对这个现象，提供的功能是:开发人员只需要关心源代码，在修改完成了之后，插件可以自动对改动的文件进行增量编译并重新加载最新的class， 而无需重启Jvm进程或者dapeng容器，从而提高开发人员的工作效率。

&ensp;&ensp;增量开发模式让之前的开发流程：coding-->stop-->compile-->run/debug，简化到了coding-->save，实现停顿无感知（1~3s）的服务开发。

&ensp;&ensp;开发人员在项目开发中只需要进行如下几个步骤，即可以进入到增量开发模式：

- 在sbt控制台中输入`~runContainer`命令，启动服务；或者通过配置IDEA控件启动服务
- 修改项目相关文件（.java/.scala/.xml/.thrift等）
- 保存文件，触发增量开发。
- 系统自动重新装载服务，从而可以进行测试。
- 从第2~4循环，进行服务开发；点击回车键即可退出。

&ensp;&ensp;具体的使用方法和在使用过程中需要注意的地方，下文进行了详细的描述。

### 前置条件
使用增量开发功能只需要如下两个前置条件：

 1. 将dapeng-sbt插件更新到2.1.1-SNAPSHOT的最新版本
 2. 将dapeng-soa更新到2.1.1-SNAPSHOT的最新版本

### 使用方法
增量开发模式的使用方法主要有两种：

 1.使用sbt的控制台进行操作：
 
&ensp;&ensp;在IDEA的Terminal标签下输入`sbt`命令进入sbt控制台，待进入控制台后，输入`~runContainer`命令(注意该命令前的`~`不能去掉)，即可在增量开发模式下启动容器，如下图：

![sbt](https://github.com/dapeng-soa/documents/blob/master/images/dapeng-hotReload/sbt.jpg?raw=true)

&ensp;&ensp;需要注意的是，在输入完命令后，控制台会在如下图所示的地方停顿。

![sbtLoading](https://github.com/dapeng-soa/documents/blob/master/images/dapeng-hotReload/sbtLoading.png?raw=true)

&ensp;&ensp;在上图位置停顿并不是代表容器启动完成，只是编译完成，容器启动还未开始。因此，在这个位置不要点击回车键，不然会退出当前的启动过程。只有当出现如下图所示的见面时才代表容器启动完成，现在就可以通过文档站点测试服务的正确性了。

![sbtDone](https://github.com/dapeng-soa/documents/blob/master/images/dapeng-hotReload/sbtDone.png?raw=true)

&ensp;&ensp;在容器启动完成之后，如果在开发中修改了项目的源文件（.java/.scala）、资源文件(.xml)亦或者是添加了新的接口（.thrift）等等修改。开发人员只需要在修改完成之后使用`鼠标`单击sbt控制台的界面，或者使用组合快捷键`Ctrl + S`即可触发增量功能，对项目进行重新编译加载，而无需开发人员重启启动容器。在完成开发之后，在sbt控制台焦点下，单击回车键即可退出。

 2. 使用IDEA控件使用增量开发模式。
 
&ensp;&ensp;在IDEA中新建sbt任务，并进行如下图配置：
 
![ideaDeply](https://github.com/dapeng-soa/documents/blob/master/images/dapeng-hotReload/ideaDeploy.png?raw=true)

 - 在Tasks目录下添加`~runContainer`命令，注意该命令前的`~`不能去掉
 - 在VM parameters目录下，设置字符编码`-Dfile.encoding=utf8`

&ensp;&ensp;在完成配置之后，只需要点击运行按钮/debug按钮，即可在增量开发模式下将容器运行起来。在启动容器后，开发过程中，在修改了项目文件之后，可以使用组合快捷键`Ctrl + S`触发增量功能，这与第一种方法有所不同。完成开发之后点击停止按钮即可退出。



