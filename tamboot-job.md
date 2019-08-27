# tamboot-job

* [概述](#概述)
* [创建定时任务](#创建定时任务)
* [配置定时任务](#配置定时任务)
* [JobDataRepository](#JobDataRepository)

## 概述

该模块基于[quartz定时任务](http://www.quartz-scheduler.org/)，简化了定时任务创建的代码。


## 创建定时任务

```java
@Component
public class SampleJob implements Job {
    private Log logger = LogFactory.getLog(getClass());

    @Override
    public void execute(Map<String, Object> params) {
        logger.info("sample job is executing");
    }
}
```


## 配置定时任务

```yml
tamboot:
  job:
    refreshCron: 0 0/1 * * * ?
    threadCount: 5
    jobs:
      - jobId: 1
        jobBeanName: sampleJob
        triggerCron: 0 0/1 * * * ?
        params:
          param1: value1
          param2: value2
```


## JobDataRepository

`JobDataRepository`的功能是存储任务数据，默认的实现是`InMemoryJobDataRepository`，从配置文件中加载任务数据。开发者可以实现自己的`JobDataRepository`，比如从数据库中加载任务数据。

