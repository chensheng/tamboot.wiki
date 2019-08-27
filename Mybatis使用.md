# tamboot-mybatis

* [概述](#概述)
* [引入模块](#引入模块)
* [通用Mapper](#通用mapper)
* [自定义Mapper](#自定义mapper)
* [自动生成Model](#自动生成model)
* [进阶用法](#进阶用法)


## 概述
框架的数据库访问层采用了[MyBatis](http://www.mybatis.org/mybatis-3/zh/index.html)，并封装了通用mapper、分布式ID生成、分页查询、乐观锁等功能。


## 引入模块

```xml
<dependency>
  <groupId>com.tamboot</groupId>
  <artifactId>tamboot-mybatis</artifactId>
</dependency>
```

## 通用Mapper
通用Mapper实现了常用的增删改查方法，只需要继承自CommonMapper就能直接使用这些方法。

* [代码示例](#代码示例)
* [常用方法](#常用方法)
* [参数说明](#参数说明)

#### 代码示例

```java
public interface SystemUserMapper extends CommonMapper<SystemUserModel, Long> {
}
```

#### 常用方法
* insert(MODEL model)
* updateById(MODEL model)
* updateNotNullById(MODEL model)
* deleteById(ID id)
* selectOneById(ID id)
* selectAllByExample(MODEL example, String[] orderBys)
* pageByExample(MODEL example, int pageNum, int pageSize, String[] orderBys)
* countByExample(MODEL example)

#### 参数说明
* example参数：匹配与example中不为空字段值相等的数据。
* orderBys参数： 排序方式，例如"create_time desc"。


## 自定义Mapper
在某些业务场景下，需要编写复杂的sql，CommonMapper的通用方法可能无法满足要求，此时可以在Mapper.java中实现自定义的方法，并创建对应的Mapper.xml文件。

* [命名规则](#命名规则)
* [查询单条数据](#查询单条数据)
* [查询多条数据](#查询多条数据)
* [分页查询数据](#分页查询数据)
* [插入数据](#插入数据)
* [更新数据](#更新数据)
* [删除数据](#删除数据)

#### 命名规则

自定义Mapper方法的命名规则，可参照以下几种格式：
* updateBy*
* deleteBy*
* selectOneBy*
* selectAllBy*
* selectOneDtoBy*
* selectAllDtoBy*
* pageBy*
* pageDtoBy*

#### 查询单条数据

```java
public interface SystemPermissionMapper extends CommonMapper<SystemPermissionModel, Long> {
    SystemPermissionModel selectOneByUrl(String url);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemPermissionMapper">
    <resultMap type="com.tamboot.admin.system.model.SystemPermissionModel" id="Model"></resultMap>

    <select id="selectOneByUrl" resultMap="Model">
        select * from system_permission where url = #{url} limit 0,1
    </select>
</mapper>
```

#### 查询多条数据

```java
public interface SystemMenuMapper extends CommonMapper<SystemMenuModel, Long> {
    List<SystemMenuModel> selectAllByParent(Long parent);

    List<SystemMenuModel> selectAllByRoleCodes(@Param("roleCodes") Collection<String> roleCodes);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemMenuMapper">
    <resultMap type="com.tamboot.admin.system.model.SystemMenuModel" id="Model"></resultMap>

    <select id="selectAllByParent" resultMap="Model">
        select * from system_menu where parent = #{parent}
    </select>

    <select id="selectAllByRoleCodes" resultMap="Model">
        select
            DISTINCT(sm.id),
            sm.name,
            sm.path,
            sm.locale,
            sm.icon,
            sm.order_index,
            sm.parent
        from system_role_menu srm
            left join system_menu sm on sm.id = srm.menu_id
        where srm.role_code in
            <foreach collection="roleCodes" item="roleCode" open="(" separator="," close=")">
                #{roleCode}
            </foreach>
    </select>
</mapper>
```

#### 分页查询数据

框架使用了插件[PageHelper](https://github.com/pagehelper/Mybatis-PageHelper)来实现分页查询，只需在Mapper接口方法加上分页参数。若有查询条件，需添加Condition类作为参数。

```java
public interface SystemRoleMapper extends CommonMapper<SystemRoleModel, Long> {
    Page<SystemRoleModel> pageByCondition(@Param("pageNum") int pageNum, 
                                          @Param("pageSize") int pageSize, 
                                          @Param("condition") PageRoleCondition condition);
}
```

```java
public class PageRoleCondition {
    private String roleCodeLike;

    private String roleNameLike;

    public String getRoleCodeLike() {
        return roleCodeLike;
    }

    public void setRoleCodeLike(String roleCodeLike) {
        this.roleCodeLike = roleCodeLike;
    }

    public String getRoleNameLike() {
        return roleNameLike;
    }

    public void setRoleNameLike(String roleNameLike) {
        this.roleNameLike = roleNameLike;
    }
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemRoleMapper">
    <resultMap id="Model" type="com.tamboot.admin.system.model.SystemRoleModel"></resultMap>

    <select id="pageByCondition" resultMap="Model">
        select
            *
        from system_role
        <where>
            <if test="@com.tamboot.common.tools.text.TextUtil@isNotEmpty(condition.roleCodeLike)">
                role_code like concat('%', #{condition.roleCodeLike}, '%')
            </if>
            <if test="@com.tamboot.common.tools.text.TextUtil@isNotEmpty(condition.roleNameLike)">
                and role_name like concat('%', #{condition.roleNameLike}, '%')
            </if>
        </where>
    </select>
</mapper>
```

#### 插入数据

在insert语句中，通用字段id、creator、create_time、modifier、modify_time、version均不用声明，框架会自动处理。

```java
public interface SystemUserMapper extends CommonMapper<SystemUserModel, Long> {
    int insertCustom(SystemUserModel model);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemUserMapper">
    <insert id="insertCustom">
        insert into system_user (
            username,
            password,
            status
        ) values (
            #{username},
            #{password},
            #{status}
        )
    </insert>
</mapper>
```

#### 更新数据

在update语句中，通用字段creator、create_time、modifier、modify_time、version均不用声明，框架会自动处理。

```java
public interface SystemUserMapper extends CommonMapper<SystemUserModel, Long> {
    int updateByUsername(SystemUserModel model);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemUserMapper">
    <update id="updateByUsername">
        update system_user
        <set>
            <if test="@com.tamboot.common.tools.text.TextUtil@isNotEmpty(password)">password = #{password},</if>
            <if test="status != null">status = #{status}</if>
        </set>
        where username = #{username}
    </update>
</mapper>
```

#### 删除数据

```java
public interface SystemRoleMapper extends CommonMapper<SystemRoleModel, Long> {
    int deleteByRoleCode(String roleCode);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemRoleMapper">
    <delete id="deleteByRoleCode">
        delete from system_role where role_code = #{roleCode}
    </delete>
</mapper>
```


## 自动生成Model

开发者可通过运行maven插件，根据数据库的表结构生成Model。

* [运行命令](#运行命令)
* [添加序列号](#添加序列号)
* [命令行参数](#命令行参数)

#### 运行命令

运行以下命令后，将根据system_user表，在com.tamboot.admin.system.model包下生成SystemUserModel.java文件。

```shell
mvn mybatis-generator:generate -Dmbg.table=system_user -Dmbg.package=com.tamboot.admin.system.model -Dmbg.model=SystemUserModel
```

#### 添加序列号
由于自动生成的Model不会自动生成serialVersionUID，开发者需手动添加。

```java
private static final long serialVersionUID = 3514782545721387801L;
```

#### 命令行参数

* mbg.table：必填，数据库表名。
* mbg.package：必填，Model所在的包名。
* mbg.model：必填，Model名称。
* mbg.jdbcUrl：可选，数据库连接，默认值为jdbc:mysql://localhost:3306/tamboot_admin_db。
* mbg.jdbcUsername：可选，数据库用户名，默认值为root。
* mbg.jdbcPassword：可选，数据库密码，默认值为Aa123456。


## 进阶用法

开发者可通过在Mapper的方法上添加@InsertConfig和@UpdateConfig注解来进行一些高级配置，比如关闭自动生成分布式ID、指定主键字段、指定数据库字段与Model字段映射关系。

* [配置参数](#配置参数)
* [数据库自增ID](#数据库自增id)
* [@InsertConfig](#insertconfig)
* [@UpdateConfig](#updateconfig)
* [InsertStrategy](#InsertStrategy)
* [UpdateStrategy](#UpdateStrategy)

#### 配置参数

参数|说明|类型|默认值
-----|-----|-----|-----
mybatis.ignoreInterceptor|是否忽略insert和update的拦截。|Boolean|false
mybatis.throwVersionLockException|当发生乐观锁错误时，是否抛出异常。默认为false，表示不抛出异常，些时需要根据update语句的返回值判断数据是否更新成功。建议将该项置设为true。|Boolean|false
mybatis.snowFlake.*|分布式id生成算法的配置||
mybatis.snowFlake.machineId|机器id，从0到1023。当应用要分布式部署时，不同服务器的应用配置不同的值。|Long|
mybatis.snowFlake.generatorStartTime|id生成器的开始时间的毫秒数，不能大于当前时间，一般采用默认值即可。|Long|1493737860828
mybatis.configuration.mapUnderscoreToCamelCase|自动将数据库表中带下划线的字段与Model中的驼峰命名的字段对应起来，使用本框架需设为true。|Boolean|false
mybatis.*|更多的配置可参考[MybatisProperties](https://github.com/mybatis/spring-boot-starter/blob/master/mybatis-spring-boot-autoconfigure/src/main/java/org/mybatis/spring/boot/autoconfigure/MybatisProperties.java)和[mybatis设置](http://www.mybatis.org/mybatis-3/zh/configuration.html#settings)||


#### 数据库自增ID

```java
public interface SystemUserMapper extends CommonMapper<SystemUserModel, Long> {
    @InsertConfig(autoInsertId=false)
    int insertCustom(SystemUserModel model);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.tamboot.admin.system.mapper.SystemUserMapper">
    <insert id="insertCustom" useGeneratedKeys="true" keyProperty="id">
        insert into system_user (
            username,
            password,
            status
        ) values (
            #{username},
            #{password},
            #{status}
        )
    </insert>
</mapper>
```

#### @InsertConfig

参数|说明|类型|默认值
----|----|----|----
autoInsertId|是否使用分布式ID算法生成id。|Boolean|true
idColumnName|数据库表主键的字段名|String|id
overrideColumn|当Model的通用字段有值时，是否使用框架生成的值覆盖原有的值。|Boolean|false
columnAndFieldMapping|指定数据库字段与Model字段的映射关系。大部分情况下该项无需配置，框架会自动将下划线命名的数据库字段映射为驼峰标识的Model字段。例：{"USER_NAME", "userName"}|String[]|
ignoreInterceptor|是否绕过对insert语句的拦截。如果绕过，则框架不会自动处理Model的通用字段，开发者需手动设置这些字段。|Boolean|false

#### @UpdateConfig

参数|说明|类型|默认值
----|----|----|----
versionColumnName|数据库表版本字段名，版本字段是用于控制记录乐观锁的。|String|version
overrideColumn|当Model的通用字段有值时，是否使用框架生成的值覆盖原有的值。|Boolean|false
columnAndFieldMapping|指定数据库字段与Model字段的映射关系。大部分情况下该项无需配置，框架会自动将下划线命名的数据库字段映射为驼峰标识的Model字段。例：{"USER_NAME", "userName"}|String[]|
versionLock|是否开启乐观锁功能。默认true，表示开启。|Boolean|true
ignoreInterceptor|是否绕过对update语句的拦截。如果绕过，则框架不会自动处理Model的通用字段，开发者需手动设置这些字段。|Boolean|false

#### InsertStrategy

默认的`InsertStrategy`实现是`SnowFlakeIdInsertStrategy`，该策略主要实现了分布式ID的自动插入功能。开发者可自定义策略（比如自动插入创建时间、创建人等信息）来替换默认策略，建议自定义策略继承自`SnowFlakeIdInsertStrategy`。可参考`tamboot-webapp`模块的`CreateInfoInsertStrategy`。

#### UpdateStrategy

默认的`UpdateStrategy`实现是`VersionLockUpdateStrategy`，该策略主要实现了乐观锁的功能。开发者可自定义策略（比如插入修改时间、修改人等信息）来替换默认策略，建议自定义策略继承自`VersionLockUpdateStrategy`。可参考`tamboot-webapp`模块的`ModifyInfoUpdateStrategy`。


