# tamboot-security

* [概述](#概述)
* [TokenRepository](#TokenRepository)
* [RoleBasedPermissionRepository](#RoleBasedPermissionRepository)
* [UserDetailsService](#UserDetailsService)
* [AuthenticationSuccessHandler](#AuthenticationSuccessHandler)
* [AuthenticationFailureHandler](#AuthenticationFailureHandler)
* [AuthenticationEntryPoint](#AuthenticationEntryPoint)
* [AccessDeniedHandler](#AccessDeniedHandler)
* [TambootAuthenticationService](#TambootAuthenticationService)
* [配置信息](#配置信息)

## 概述

该模块基于spring security，封装了通用登录、自定义登录、登录凭证存储、访问权限存储、可动态配置的访问权限等功能。


## TokenRepository

`TokenRepository`的功能是存取用户登录凭证信息，默认的实现是`InMemoryTokenRepository`，将登录凭证信息存储在本地内存。默认存储方式只适用于单机系统，开发者可实现自己的存储方式来适应分布式系统。具体实现可参考`tamboot-webapp`模块的`RedisTokenRepository`，使用redis来存取登录凭证信息。


## RoleBasedPermissionRepository

`RoleBasedPermissionRepository`的功能是存取访问权限信息，默认的实现是`InMemoryRoleBasedPermissionRepository`，将访问权限信息存储在本地内存。默认存储方式只适用于单机系统，开发者可实现自己的存储方式来适应分布式系统。具体实现可参考`RedisRoleBasedPermissionRepository`，使用redis来存取访问权限信息。


## UserDetailsService

`UserDetailsService`的功能是根据username查询用户信息（用户名、密码、角色等），默认的实现是`InMemoryUserDetailsManager`，将配置文件中配置的用户信息加载到本地内存，然后再根据username从本地内存查用户。开发者可实现自己的`UserDetailsService`，比如从数据库中查询用户信息，下面是一个例子。

```java
@Service
public class DatabaseUserDetailsService implements UserDetailsService {
    @Autowired
    private SystemUserService systemUserService;

    @Autowired
    private SystemRoleService systemRoleService;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        SystemUserModel user = systemUserService.findByUsername(username);
        if (user == null) {
            throw new UsernameNotFoundException("username not found");
        }

        boolean isUserDisabled = (user.getStatus() == null || user.getStatus().equals(UserStatus.DISABLED));
        String[] roles = systemRoleService.findRolesForUser(user.getId());
        return TambootUserDetails
                .init(user.getId(), user.getUsername(), user.getPassword())
                .disabled(isUserDisabled)
                .roles(roles)
                .build();
    }
}
```


## AuthenticationSuccessHandler

使用`通用登录`进行登录时，如果登录成功，则会调用`AuthenticationSuccessHandler`，默认实现是`SavedRequestAwareAuthenticationSuccessHandler`，直接重定向到`/`根目录。开发者可以实现自己的handler来进行特定的逻辑处理，比如返回登录成功的json格式数据。具体的实现可参考`tamboot-webapp`模块的`JsonResponseAuthenticationSuccessHandler`。


## AuthenticationFailureHandler

使用`通用登录`进行登录时，如果登失败，则会调用`AuthenticationFailureHandler`，默认实现是`SimpleUrlAuthenticationFailureHandler`，直接返回401 Unauthorized错误。开发者可以实现自己的handler来进行特定的逻辑处理，比如返回登录失败的json格式数据。具体的实现可参考`tamboot-webapp`模块的`JsonResponseAuthenticationFailureHandler`。


## AuthenticationEntryPoint

当用户在没有登录的情况下，访问需要登录才能访问的地址时，系统就会调用`AuthenticationEntryPoint`，默认实现方式是重定向到`/`根目录。开发者可以实现自己的`AuthenticationEntryPoint`来进行特定的逻辑处理，比如返回用户未登录的json格式数据。具体的实现可参考`tamboot-webapp`模块的`JsonResponseAuthenticationEntryPoint`。


## AccessDeniedHandler

当用户访问没有权限访问的地址时，系统就会调用`AccessDeniedHandler`，默认实现是`AccessDeniedHandlerImpl`，直接返回403 Forbidden错误。开发者可以实现自己的`AccessDeniedHandler`来进行特定的逻辑处理，比如返回用户无权限的json格式数据。具体的实现可参考`tamboot-webapp`模块的`JsonResponseAccessDeniedHandler`。


## TambootAuthenticationService

`TambootAuthenticationService`提供了`login`和`logout`，开发者可使用这两个方法实现自定义的登录、登出接口，比如实现微信公众号的授权登录。下面是一段微信公众号授权登录的伪代码。

```java
@Service
@Transactional(readOnly = true)
public class WxmpServiceImpl implements WxmpService {
	@Autowired
	private MpAppContext mpAppContext;
	
	@Autowired
	private TambootAuthenticationService authenticationService;
	
	@Autowired
	private SystemUserService userService;	

	@Override
	@Transactional(readOnly = false)
	public String login(HttpServletRequest request, HttpServletResponse response, String code) {
		if (StringUtil.isEmpty(code)) {
			throw new BusinessException("请求参数code不能为空");
		}
		
		AuthAccessTokenResponse authResp = mpAppContext.getAuthHelper().fetchAuthAccessToken(code);
		if (authResp == null || !authResp.isOk()) {
			throw new BusinessException("微信授权失败");
		}
		
		SystemUser existingUser = userService.findWxmpUser(authResp.getOpenId());
		if (existingUser != null) {
			return authenticationService.login(existingUser.getUsername(), request, response);
		}
		
		SystemUser newUser = userService.createWxmpUser(authResp.getOpenId);
		return authenticationService.login(newUser.getUsername(), request, response);
	}
}
```

## 配置信息

参数|说明|类型|默认值
-----|-----|-----|-----
spring.security.useRedisRepo|是否使用redis来保存登录凭证、访问权限等系统安全有关的数据。默认为false，表示将这些数据保存在本地内存中。|Boolean|false
spring.security.loginPath|登录接口地址。如果该项未配置，则系统内置的登录接口不可用，开发者可实现自己的登录接口。|String|
spring.security.ignoringAntMatchers|绕过权限检查的接口请求地址，采用ant path格式。比如一些接口数据不需要用户登录就能访问，则可通过该配置项绕过权限检查。|String[]|
spring.security.interceptAntMatcher|检查权限时，只检查满足指定ant path格式的接口请求地址，其它地址均绕过。默认为空，表示检查除了ignoringAntMatchers外的所有接口地址。|String|
spring.security.tokenExpirySeconds|登录凭证失效时长，单位:秒，默认为一个月。|Integer|2592000
spring.security.rejectPublicInvocations|当系统未配置访问权限信息时，是否拒绝所有的接口访问请求。|Boolean|true