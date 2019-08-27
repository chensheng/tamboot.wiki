# tamboot-web

* [概述](#概述)
* [ResponseBodyDecorator](#ResponseBodyDecorator)
* [@IgnoreResponseWrapper](#@IgnoreResponseWrapper)
* [更多配置](#更多配置)

## 概述

该模块基于spring mvc，封装了统一格式返回值、接口参数校验、系统异常处理、业务异常处理等功能。


## ResponseBodyDecorator

开发者可实现该接口，根据实际应用场景修改接口返回值。可参考`tamboot-webapp`模块的`PageResponseBodyDecorator`。


## @IgnoreResponseWrapper

开发者可通过将`@IgnoreResponseWrapper`注解添加在controller方法上，来跳过对接口返回结果的包装，直接返回原始数据。


## 更多配置

参考Spring Boot的配置[spring.mvc.*](https://docs.spring.io/spring-boot/docs/2.1.5.RELEASE/reference/htmlsingle/#common-application-properties)和[WebMvcProperties](https://github.com/spring-projects/spring-boot/blob/v2.1.5.RELEASE/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/web/servlet/WebMvcProperties.java)。

