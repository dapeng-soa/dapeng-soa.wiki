## 1.概述
本文档是Dapeng自动化部署平台的设计文档, 旨在提供一套平台,标准化以及简化系统上线发布的流程, 减轻运维的工作压力.

## 2.平台架构
系统分为两个部分:
1. deploy-server
>deploy-server将服务运行所需要的所有配置项入库, 负责生成运行所需的配置文件(一般为yml), 并指示agent进行系统的发布/回滚等.
2. deploy-agent(以下简称agent).
>agent部署在服务节点上, 并接收deploy-server的指令并根据指令做具体的操作.

## 3.配置管理
配置管理员通过平台修改配置项:

![配置管理](https://github.com/dapeng-soa/documents/blob/master/images/deployServer/config.png?raw=true)

配置项包括:
- 环境集信息(对应数据模型为t_set): 用于区分不同的环境, 例如:测试环境, 演示环境, 生产环境等
- 节点信息(对应数据模型为t_host): 描述某环境下的某个节点信息, 一般是指宿主机. 例如:测试环境下的sandbox1, 生产环境的app-5等
- 服务信息(对应数据模型为t_service): 描述服务信息, 例如服务名,镜像名等
- 配置项(对应数据模型为t_environment): 描述具体的配置项信息
- 部署信息(对应数据模型为t_deploy_unit): 描述服务的部署信息
- 部署历史信息(对应数据模型为t_deploy_journal): 描述服务的历史部署信息
>其中, 配置项可出现在t_set, t_host以及t_service中, 优先级为t_set<t_host<t_service. 但通常建议只把配置项配置到t_set级别上, 以实现最大程度的信息共享
>通过环境集/节点/服务/配置项的组合, 我们可以生成部署信息.

### 3.1 环境集管理
包括新建/修改/禁用/查找等功能. 选定环境集后, 可直接管理该环境集的配置项信息.
### 3.2 节点信息管理
包括新建/修改/禁用/查找等功能. 选定节点后, 可直接管理该节点的配置项信息.
### 3.3 服务信息管理
包括新建/修改/禁用/查找等功能. 选定服务后, 可直接管理该服务的配置项信息.

## 4.部署管理
通过部署管理模块, 实现服务的发布/回滚/启停/摘除等功能.
同时, 我们还需要根据注册中心的实时数据, 跟数据库的设定数据做比较, 不一致的话需要告警(健康度: 小于2个节点的服务, 背景黄色, 没有节点的服务, 灰色. )
有2个维度去展现该功能模块:
### 4.1 节点维度
从t_deploy_unit中根据host分组(选定某环境集后), 展示所有主机的服务信息.(初始情况下列表为空)
包括:新建部署(如果点击某节点, 那么就是基于该节点的部署)/升级服务/回滚服务/重启服务/停止服务等功能.

### 4.2 服务维度
从t_deploy_unit中根据service分组(选定某环境集后), 展示所有服务的信息.
包括:新建部署(如果点击某服务, 那么就是基于该服务的部署)/升级服务/回滚服务/重启服务/停止服务等功能.

## 5.数据模型
![DataModel](https://github.com/dapeng-soa/documents/blob/master/images/deployServer/data-model.png?raw=true)
```
CREATE SCHEMA IF NOT EXISTS `deploy_server` DEFAULT CHARACTER SET utf8 ;
USE `deploy_server` ;

-- -----------------------------------------------------
-- Table `deploy_server`.`t_set`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_set` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NULL COMMENT '环境集名称, 例如sandbox1, demo, onlineDemo, ',
  `remark` VARCHAR(255) NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '环境集信息表';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_host`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_host` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `set_id` INT NOT NULL COMMENT '对应的环境集id',
  `name` VARCHAR(45) NOT NULL COMMENT '节点(宿主机)名称, 例如app-5',
  `remark` VARCHAR(255) NULL,
  `ip` INT NOT NULL COMMENT '该节点IP信息',
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '节点信息表';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_environment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_environment` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `key` VARCHAR(45) NOT NULL,
  `value` VARCHAR(255) NOT NULL,
  `flag` SMALLINT(2) NOT NULL COMMENT '变量类型,1:普通(common);2:卷(volume);3:ip(extHost);4:端口(port);5:label(label);6:other(other)',
  `remark` VARCHAR(255) NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '环境变量信息表';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_set_env`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`t_set_env` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `set_id` INT NOT NULL,
  `env_id` INT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = 'set-env中间表,优先级:service>host>set,  建议只配set的环境变量';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_host_env`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_host_env` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `host_id` INT NOT NULL,
  `env_id` INT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = 'host-env中间表,优先级:service>host>set, 不建议配host的环境变量';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_service`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_service` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `set_id` INT NOT NULL,
  `host_id` INT NOT NULL,
  `name` VARCHAR(45) NOT NULL COMMENT '服务名称',
  `image` VARCHAR(128) NOT NULL COMMENT '镜像',
  `remark` VARCHAR(255) NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '服务信息表';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_service_env`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_service_env` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `service_id` INT NOT NULL,
  `env_id` INT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = 'service-env中间表, 优先级:service>host>set, 不建议配service的环境变量';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_deploy_unit`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_deploy_unit` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `set_id` INT NOT NULL,
  `host_id` INT NOT NULL,
  `service_id` INT NULL,
  `git_tag` VARCHAR(45) NOT NULL COMMENT '部署的tag号',
  `image_tag` VARCHAR(45) NULL COMMENT '镜像tag',
  `created_at` DATETIME NOT NULL,
  `updated_at` TIMESTAMP(0) NULL DEFAULT 'CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP(0)',
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '部署单元';


-- -----------------------------------------------------
-- Table `deploy_server`.`t_deploy_journal`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `deploy_server`.`t_deploy_journal` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `set_id` INT NOT NULL,
  `host_id` INT NOT NULL,
  `service_id` INT NULL,
  `git_tag` VARCHAR(45) NOT NULL COMMENT '部署的tag号',
  `image_tag` VARCHAR(45) NULL COMMENT '镜像tag',
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '部署流水表';
```