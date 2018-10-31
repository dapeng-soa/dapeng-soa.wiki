
## 增量开发模式的实现

### 背景

&ensp;&ensp;在原有的服务开发模式中，对源代码修改后，需要开发人员手动重启整个JVM，重新对服务进行编译加载。针对这个场景，我们希望在服务的开发模式下，可以进行增量开发：在对项目文件（.java/.scala/.xml/.thrift等)进行修改之后，程序可以自动对修改后的文件进行编译，并重启服务，而无需开发人员手动重启JVM，提高其工作效率。

&ensp;&ensp;针对增量开发需要解决的两个主要问题：
 
 - 对修改文件的监控和编译
 - 对服务的reload


### 文件监控

&ensp;&ensp;针对变化文件的监控，增量开发模式中采取了sbt内嵌的增量编译功能。使用sbt的增量编译功能，仅仅只需要在sbt命令前加上`~`符号。该符号表示的意思是当sbt监测到项目文件变化时，sbt会对变化的文件进行编译，同时sbt会再次运行该命令。

&ensp;&ensp;使用sbt内嵌的增量编译功能的好处有：sbt可以监测所有与项目相关文件的变化；同时sbt的增量编译仅对变化的文件进行编译（.thrift文件除外），无需重新编译所有的文件，提高的服务的加载速度。


### 服务的reload

&ensp;&ensp;我们使用了的dapeng-sbt插件来实现服务的reload，在插件中的runContainer命令中添加了reloadApplication()函数来实现对修改后的服务的重新加载。同时为了避免在第一次运行runContainer命令时对服务进行重载，而启动dapeng容器，为此而添加了一个开关，在dapeng容器启动之后将开关打开，保证增量编译后服务可以重新加载。代码如下：
```
  override lazy val projectSettings = Seq(
    runContainer := {
      logger.info("starting dapeng container....")
      val projectPath: String = (baseDirectory in Compile).value.getAbsolutePath
      System.setProperty("soa.base", projectPath)

      println(s" projectPath: ${projectPath}")

      loadSystemProperties(new File(projectPath + "/dapeng.properties"))
      val dependentClasspaths = (fullClasspath in Compile).value.map(
        _.data.toURI.toURL
      )
      val classpathsWithDapeng = dependentClasspaths.toList
      if (flag) {
        reloadApplication(classpathsWithDapeng)
      }
      if (!flag) {
        runDapeng(classpathsWithDapeng)
      }
    },
    logLevel in runContainer := Level.Info
  )
```

&ensp;&ensp;在服务的重载过程中，为了尽可能的加快服务的加载过程，我们只对dapeng容器内的Application进行了卸载和重新注册，同时为了保证文档站点的更新，同时也对到dapeng容器的ApiDocPlugin插件进行了重启。如此，我们并未重启整个容器，也并未重启所有的插件，即可将修改的application重新装载到dapeng容器中，来实现服务的增量开发。具体的实现代码和说明如下所示：

```
def reloadApplication(appClasspaths: Seq[URL]): Unit = {

    //首先通过反射得到dapeng容器和原有的application及其unregister方法
    //将原有的application 从dapeng容器内卸载掉。
    println("================ reloadApplication ================")
    val containerClassLoader = this.getClass.getClassLoader
    val containerFactoryClz = containerClassLoader.loadClass("com.github.dapeng.api.ContainerFactory")
    val getContainerMethod = containerFactoryClz.getMethod("getContainer")
    val container = getContainerMethod.invoke(containerFactoryClz)
    val getAppMethod = container.getClass.getMethod("getApplications")
    val oldApplication:Application = getAppMethod.invoke(container).asInstanceOf[java.util.List[Application]].get(0)
    val unregisterAppMethod = container.getClass.getMethod("unregister方法
    Application", Class.forName("com.github.dapeng.core.Application"))
    unregisterAppMethod.invoke(container,oldApplication)
    println(s"================ unregisterApp [ $oldApplication ] done ================")

    //通过编译后的classpaths来得到所有的新的appClassLoader
    val applicationLibs: List[URL] = appClasspaths.toList
    val appClassLoader = new ApplicationClassLoader(applicationLibs.toArray, null, containerClassLoader)
    val applicationCLs = new util.ArrayList[ClassLoader]
    applicationCLs.add(appClassLoader)

    //通过反射得到dapeng容器的所有插件及其registerPlugin方法
    val getPluginsMethod = container.getClass.getMethod("getPlugins")
    val plugins:util.List[Plugin]= getPluginsMethod.invoke(container).asInstanceOf[java.util.List[Plugin]]

    val getRegPluMethod = container.getClass.getMethod("registerPlugin", Class.forName("com.github.dapeng.api.Plugin"))
   
    //删除掉原有的SpringAppLoader插件，新建SpringAppLoader插件，
    //从而将新的application注册到dapeng容器
    val size = plugins.size() - 1
    for ( i <- (0 to size).reverse){
      if (plugins.get(i).isInstanceOf[SpringAppLoader]) {
        println("============== Re-registration SpringAppLoader plugin ========================")
        plugins.remove(i)
        val newSpringPlugin = new SpringAppLoader(container.asInstanceOf[Container], applicationCLs)
        getRegPluMethod.invoke(container,newSpringPlugin)
        newSpringPlugin.start()
        println("============== new SpringAppLoader plugin  start done ========================")
      }
    }
    //重新启动ApiDocPlugin插件，保证文档站点的更新。
    plugins.foreach{ item =>
      if (item.isInstanceOf[ApiDocPlugin插件，保存文档站点的更新。]) {
        println("============== restart ApiDocPlugin ==========================")
        item.stop()
        item.start()
        println("============== restart ApiDocPlugin done ==========================")
      }
    }
  }
```

&ensp;&ensp;将原有的application从dapeng容器卸载时，需要注意的是，我们同时需要将zk上的原有的服务节点删除掉，因为在注册新的application时，会在zk重新注册一个新的临时节点，如果不加以删除，会存在两个相同的服务节点。为此，对dapeng容器中的unregisterService方法进行了实现，具体代码如下：


```
    public void unregisterService(String serverName, String versionName) {
        try {
            String path = "/soa/runtime/services/" + serverName;
            String instPath =  SoaSystemEnvProperties.SOA_CONTAINER_IP + ":" + SoaSystemEnvProperties.SOA_CONTAINER_PORT + ":" + versionName;
            LOGGER.info(" logger zookeeper unRegister service: " + path);
            //获取当前服务的下的子节点
            List<String> children = serverZk.zk.getChildren(path, false);
            children.forEach(child -> {
            //删除本地服务的节点
                if(child.contains(instPath)){
                    try {
                        String fullPath = path + "/" + child;
                        serverZk.zk.delete(fullPath,-1);
                    } catch (InterruptedException | KeeperException e) {
                        LOGGER.error(e.getMessage(), e);
                    }
                }
            });
        } catch (Exception e) {
            LOGGER.error(e.getMessage(), e);
        }
    }
```