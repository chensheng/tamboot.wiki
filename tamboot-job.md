# tamboot-job

* [概述](#概述)
* [创建定时任务](#创建定时任务)
* [配置定时任务](#配置定时任务)
* [JobDataRepository](#JobDataRepository)
* [更多配置](#更多配置)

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


## 更多配置

参数|说明|类型|默认值
-----|-----|-----|-----
tamboot.job.refreshCron|刷新任务数据的时机，默认是每一分钟刷新一次，使用cron表达式。|String|0 0/1 * * * ?
tamboot.job.threadCount|运行任务的线程池的总线程数|Integer|5
tamboot.job.jobs|定时任务数据(使用默认的JobDataRepository时有效)|JobData[]|
tamboot.job.jobs[].jobId|定时任务id，不能重复。|String|
tamboot.job.jobs[].jobBeanName|定时任务bean的名称，bean必须实现自com.tamboot.job.core.Job。|String|
tamboot.job.jobs[].triggerCron|定时任务触发的时机，使用cron表达式。|String|
tamboot.job.jobs[].params|定时任务参数|Map<String, Object>|

