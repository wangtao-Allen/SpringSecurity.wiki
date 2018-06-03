spring Security

认证和授权

URL权限,方法权限,数据间的权限

    //开启basic验证,设置用户名和密码
    security:
    	user:
        	name: wangtao
        	password: 123456
      basic:
        enabled: true

1.从页面上显示当前登陆的用户名

    sec:authentication="name"
    
    <html xmlns:th="http://www.thymeleaf.org"
    
          xmlns:sec="http://www.thymeleaf.org/thymeleaf-extras-springsecurity4"><!-- Thymeleaf为我们提供的Spring Security的标签支持 -->
    
    <head>
    
        <meta content="text/html;charset=UTF-8"/>
    
        <title sec:authentication="name"></title> <!-- 获得当前用户的用户名 -->
    

2.如果想在程序中获得当前登陆用户对应的对象

    UserDetails userDetails = (UserDetails) SecurityContextHolder.getContext()
    
        .getAuthentication()
    
        .getPrincipal();
    

3.如果想获得当前登陆用户所拥有的所有权限

    GrantedAuthority[] authorities = userDetails.getAuthorities();

4.开启csrf

    .and().csrf().csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse());


