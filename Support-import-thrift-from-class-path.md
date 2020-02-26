目前，代码生成器只能从项目的源文件目录中 import thrift,对于一些公共的数据模型，例如：PageRequest, PageResponse等，在每个项目中都需要复制这些文件。

修改方案：
include “path/to/some.thrift"

1. 从当前thrift文件的目录，做相当定位。
2. 如果在目录中没有找到，则从当前 CLASSPATH 中搜索Resouce路径。路径：thrifts/path/to/some.thrift。

后续，公共的 thrift 文件可以放到一个 base.jar 中，其他API项目加上这个依赖即可。当编译生成的文件仍然保持在当前 API项目中，仍然在每个用到的项目中会出现重复。