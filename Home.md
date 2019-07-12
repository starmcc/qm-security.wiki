# 开始使用

开始使用前，请先了解框架其他说明文档，以便快速进入开发状态。

## Step.1 - 加入Maven依赖

>  [点击查看最新版本(Releases)](https://github.com/starmcc/qm-security/releases)

> 导入依赖库包

> 可在maven中央仓库搜索 https://search.maven.org/

```xml
<dependency>
    <groupId>com.starmcc</groupId>
    <artifactId>qm-security</artifactId>
    <version>1.0.2</version>
</dependency>
```

注意：需要`servlet-api`、`spring-web`、`spring-webmvc` 的支持，一般`spring boot web`依赖会全部集成。

## Step.2 - 创建配置类

> 创建类`SecurityConfig`

```Java
@Configuration
public class SecurityConfig implements WebMvcConfigurer {

    @Autowired
    private MyRealm myRealm;

    /**
     * 初始化QmSecurity安全框架
     * 重写WebMvcConfigurer的addInterceptors方法
     *
     * @param registry
     */
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // setTokenSecret 设置token加密秘钥
        QmSecurityContent.setTokenSecret("shdioadnscoi21s90nbjio");
        // 设置请求头和响应头中携带token的字段名 默认为token
        QmSecurityContent.setHeaderTokenKeyName("token");
        // 设置加密次数 默认2次
        QmSecurityContent.setEncryptNumber(2);
        // 设置自定义的realm (这里需要注意的是,自定义的realm如果需要spring注入内容请交由Spring管理)
        QmSecurityContent.setRealm(myRealm);
        // 设置排除URI校验集合
        List<String> passUris = new ArrayList<>();
        passUris.add("/upload/**");
        passUris.add("/system/basic/**");
        QmSecurityContent.setPassUris(passUris);
        // 把框架添加到拦截器队列中,设置接管所有访问路径。
        InterceptorRegistration interceptor = registry.addInterceptor(new QmSecurityInterceptor());
        // 添加拦截路径
        interceptor.addPathPatterns("/**");
        // 设置拦截器的优先级
        interceptor.order(2);
        // 添加静态路径排除
        interceptor.excludePathPatterns("/views/**");
    }

}

```

## Step.3 - 创建Realm

> 创建自定义的`MyRealm`并实现`QmSecurityRealm`接口

```java
@Component
public class MyRealm implements QmSecurityRealm {

    @Override
    public List<String> authorizationMatchingURI(QmUserInfo qmUserInfo) {
        // 相关业务处理，并获取该用户的授权URI
        List<String> list = new ArrayList<>();
        list.add("/**");
        return list;
    }

    @Override
    public QmUserInfo authorizationUserInfo(QmUserInfo qmUserInfo, HttpServletRequest request, HttpServletResponse response) {
        // 对该用户进行认证处理，如果返回空，则表示拦截该用户。
        return qmUserInfo;
    }

    @Override
    public void noPassCallBack(int type, HttpServletRequest request, HttpServletResponse response) throws Exception {
        response.getWriter().print("安全检测不通过!");
    }
}

```



## Step.4 - 登录接口示例

> 使用`@QmPass`注解标注登录接口

```java
/**
* 登录示例
* 增加该@QmPass注解表示该方法不校验登录和权限。
* @param username
* @param password
* @return
*/
@QmPass
@PostMapping("/login")
public String login(@QmBody String username, @QmBody String password) {
    User user = userService.login(username, password);
    if (user == null) {
        // 登录失败
        return super.sendJSON(QmCode._2, "登录失败！", null);
    }
    // 利用QmSecurityManager获取qmbject实例。
    Qmbject qmbject = QmSecurityManager.getQmbject();
    // 创建token签名信息QmUserInfo，并配置该对象的信息
    QmUserInfo qmUserInfo = new QmUserInfo();
    // identify为必须字段，用户唯一识别
    qmUserInfo.setIdentify(user.getUserName());
    // 设置用户缓存对象
    qmUserInfo.setUser(JSON.toJSONString(user));
    // 设置token失效时间 (秒) 10分钟token失效
    qmUserInfo.setTokenExpireTime(60 * 10);
    // 调用login方法，并设置他的过期时间，生成token
    String token = null;
    try {
        token = qmbject.login(qmUserInfo);
    } catch (QmSecurityQmUserInfoException e) {
        // qmUserInfo参数异常
        e.printStackTrace();
        return super.sendJSON(QmCode._3, "qmUserInfo参数异常!", null);
    } catch (QmSecurityCreateTokenException e) {
        // 签发token时发生了异常
        e.printStackTrace();
        return super.sendJSON(QmCode._3, "签名时发生了异常!", null);
    }
    // 将token返回给前端
    return super.sendJSON(QmCode._1, token);
}
```

## **Step.5** - 进入开发

1. 访问其他接口时，请求中的`header`附加`token`参数。
2. `token`校验失败，授权失败，URI授权失败，过期，都会直接被拦截，同时回调`MyRealm`的`noPassCallBack`方法，`type`为对应的值。
3. 详细请参照[Realm认证回调帮助文档](https://github.com/starmcc/qm-security/wiki/realm)