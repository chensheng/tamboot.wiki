# tamboot-redis

* [概述](#概述)
* [引入模块](#引入模块)
* [创建命名空间](#创建命名空间)
* [创建redis模板](#创建redis模板)
* [使用redis模板](#使用redis模板)
* [分布式锁](#分布式锁)
* [全局命名空间](#全局命名空间)
* [配置信息](#配置信息)


## 概述
tamboot-redis模块基于[spring-data-redis](https://spring.io/projects/spring-data-redis)，封装了常用的redis操作，并实现命名空间、分布式锁功能。


## 引入模块

```xml
<dependency>
  <groupId>com.tamboot</groupId>
  <artifactId>tamboot-redis</artifactId>
</dependency>
```


## 创建命名空间
命名空间可以防止redis的key产生冲突，一般使用枚举值enum。

```java
public enum CustomRedisNamespace {
    TOKEN("token", "用户登录凭证"),
    CONFIG("config", "系统安全配置信息");

    private String code;

    private String msg;

    CustomRedisNamespace(String code, String msg) {
        this.code = code;
        this.msg = msg;
    }

    public String getCode() {
        return code;
    }

    public String getMsg() {
        return msg;
    }
}
```


## 创建redis模板
开发者需继承`TambootRedisTemplate`，并将其注册为spring的bean。

```java
public class CustomRedisTemplate extends TambootRedisTemplate<CustomRedisNamespace> {
    public CustomRedisTemplate(RedisTemplate redisTemplate) {
        super(redisTemplate);
    }

    @Override
    protected String resolveNamespaceValue(CustomRedisNamespace namespace) {
        return "customApp:" + namespace.getCode();
    }
}
```

```java
@Configuration
public class CustomConfig {
    @Bean
    public CustomRedisTemplate customRedisTemplate(RedisTemplate redisTemplate) {
        return new CustomerRedisTemplate(redisTemplate);
    } 
}
```


## 使用redis模板

```java
@Service
public class TestServiceImpl implements TestService {
    @Autowired
    private CustomRedisTemplate customRedisTemplate;

    @Override
    public void test() {
        customRedisTemplate.set(CustomRedisNamespace.CONFIG, "key", "value");
    }
}
```


## 分布式锁

方法 | 说明
-----|-----
lock(T namespace, String key, Duration timeout) | 尝试获取锁。如果该锁还未被释放，则获取失败，返回false。反之则获取成功，返回true，且经过timeout时长后，该锁将自动释放。
releaseLock(T namespace, String key) | 手动释放锁。在某些场景下，锁可能已获取成功，但后续的业务处理出现异常，需要释放锁来避免资源的占用，此时可以在finally中使用该方法来手机释放锁。
lockInDuration(T namespace, String key, Duration duration, long concurrent) | 尝试获取锁。该锁表示某个时间段内最多允许n个线程或进程同时获得锁。


## 全局命名空间

可通过配置`spring.redis.namespace`的值来定义全局命名空间，默认值为`tamboot`。


## 配置信息

参数|说明|类型|默认值
----|----|----|----
spring.redis.namespace|全局命名空间|String|tamboot
spring.redis.url|redis连接URL. 包含host、port、password等信息，user信息可忽略。 例子: redis://user:password@example.com:6379|String|
spring.redis.host|redis服务器主机名或ip地址|String|
spring.redis.port|redis服务器端口|Integer|6379
spring.redis.password|登录redis服务器的密码|String|
spring.redis.ssl|是否开启SSL|Boolean|false
spring.redis.timeout|redis连接的超时时间|Duration|60s
spring.redis.sentinel.master|哨兵模式的redis server|String|
spring.redis.sentinel.nodes|哨兵模式的redis地址。例如: 192.167.1.168:26379,192.168.1.168:26379,192.168.1.169:26379|String|
spring.redis.lettuce.pool.maxActive|连接池的最大连接数。负值表示不限制。|Integer|8
spring.redis.lettuce.pool.maxIdle|连接池的最大空闲连接数。负值表示不限制。|Integer|8
spring.redis.lettuce.pool.maxWait|获取连接的最大等待时长，超过该时长还未获取到连接则会抛出异常。负值表示一直等待。|Duration|-1ms
spring.redis.lettuce.pool.minIdle|连接池的最小空闲连接数，空闲连接小于该值时，会新建连接。|Integer|0
spring.redis.lettuce.shutdownTimeout|关闭lettuce的超时时间|Duration|100ms
