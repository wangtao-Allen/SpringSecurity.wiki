# spring Security

### 认证和授权

##### URL权限,方法权限,数据间的权限

- 验证应用程序每一个URL
- 生成登录表单对象
- 通过用户/密码进行表单验证
- 用户注销
- 阻止CSRF攻击
- 设置安全请求头
- 集成servletAPI

AbstractSecurityWebApplicationInitializer确保springSecurityFilterChain得到注册

```java
//开启basic验证,设置用户名和密码
security:
	user:
    	name: wangtao
    	password: 123456
  basic:
    enabled: true
```

#### 1.从页面上显示当前登陆的用户名

```html
sec:authentication="name"

<html xmlns:th="http://www.thymeleaf.org"

      xmlns:sec="http://www.thymeleaf.org/thymeleaf-extras-springsecurity4"><!-- Thymeleaf为我们提供的Spring Security的标签支持 -->

<head>

    <meta content="text/html;charset=UTF-8"/>

    <title sec:authentication="name"></title> <!-- 获得当前用户的用户名 -->

```

#### 2.如果想在程序中获得当前登陆用户对应的对象

```java
UserDetails userDetails = (UserDetails) SecurityContextHolder.getContext()

    .getAuthentication()

    .getPrincipal();

```

#### 3.如果想获得当前登陆用户所拥有的所有权限

```java
GrantedAuthority[] authorities = userDetails.getAuthorities();
```

#### 4.开启csrf

```java
.and().csrf().csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse());
```

#### 5.注销

- 清除http session

- 清除rememberme状态

- 清除上下文SecurityContextHolder

- 重定向/login?logout

  ```
  .logout()
         //如果开启CSRF，请求必须为POST
         .logoutUrl("/logout")
         //注销成功后，跳转页面
         .logoutSuccessUrl("/index")
         //清除无效session
         .invalidateHttpSession(true)
         //自定义LogoutSuccessHandler.class。如果该类生效。忽略logoutSuccessUrl
         .logoutSuccessHandler(logoutSuccessHandler)
         //添加LogoutHandler
         .addLogoutHandler(logoutHandler)                                         
         //删除cookie              
         .deleteCookies(cookieNamesToClear) 
  ```