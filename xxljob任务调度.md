# tamboot-xxljob-client

* [概述](#概述)
* [引入模块](#引入模块)
* [最小配置](#最小配置)
* [实现定时任务](#实现定时任务)
* [配置信息](#配置信息)


## 概述

tamboot-xxljob-client封装了分布式任务调度平台[xxl-job](http://www.xuxueli.com/xxl-job/#/)的客户端，引入tamboot-xxljob-client后，进行简单的配置就能使用。


## 引入模块

```xml
<dependency>
  <groupId>com.tamboot</groupId>
  <artifactId>tamboot-xxljob-client</artifactId>
</dependency>
```


## 最小配置

```yml
tamboot:
  xxljob:
    client:
      appName: tamboot-sample
      adminAddresses: http://127.0.0.1:8989
      accessToken: 123456
```


## 实现定时任务

开发者只需要继承IJobHandler，并添加@Component和@JobHandler注解，就能实现一个定时任务。

```java
@Component
@JobHandler("testXxlJob")
public class TestXxlJob extends IJobHandler {
    private static final Logger logger = LoggerFactory.getLogger(TestXxlJob.class);

    @Override
    public ReturnT<String> execute(String s) throws Exception {
        logger.info("test xxl job is running");
        return ReturnT.SUCCESS;
    }
}
```


## 配置信息

参数|说明|类型|默认值
----|----|----|----
tamboot.xxljob.client.appName|执行器AppName [选填]：执行器心跳注册分组依据；为空则关闭自动注册|String|
tamboot.xxljob.client.adminAddresses|调度中心部署跟地址 [选填]：如调度中心集群部署存在多个地址则用逗号分隔。执行器将会使用该地址进行"执行器心跳注册"和"任务结果回调"；为空则关闭自动注册；|String|
tamboot.xxljob.client.ip|执行器IP [选填]：默认为空表示自动获取IP，多网卡时可手动设置指定IP，该IP不会绑定Host仅作为通讯实用；地址信息用于 "执行器注册" 和 "调度中心请求并触发任务"；|String|
tamboot.xxljob.client.port|执行器端口号 [选填]：小于等于0则自动获取；默认端口为9999，单机部署多个执行器时，注意要配置不同执行器端口；|Integer|9999
tamboot.xxljob.client.accessToken|执行器通讯TOKEN [选填]：非空时启用；|String|
tamboot.xxljob.client.logPath|执行器运行日志文件存储磁盘路径 [选填] ：需要对该路径拥有读写权限；为空则使用默认路径；|String|
tamboot.xxljob.client.logRetentionDays|执行器日志保存天数 [选填] ：值大于3时生效，启用执行器Log文件定期清理功能，否则不生效；|Integer|

