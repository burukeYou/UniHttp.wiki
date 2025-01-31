# 2、快速开始
## 2.1、引入依赖
建议使用最新版本 [版本列表](https://central.sonatype.com/artifact/io.github.burukeyou/uniapi-http/versions)

```xml
    <dependency>
      <groupId>io.github.burukeyou</groupId>
      <artifactId>uniapi-http</artifactId>
      <version>0.2.3</version>
    </dependency>
```


如果是非spring环境，请手动再依赖spring-context,  否则请忽略

```xml
 <dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.3.23</version>
</dependency>
```

## 2.2、简易对接接口
在类上标记@HttpAPI注解，用于表示定义一个Http接口的信息, 然后就可以去编写每个方法去对接每个接口。 
如下面两个方法的配置则对接了 GET http://localhost:8080/getUser和 POST http://localhost:8080/addUser 两个接口
方法返回值定义成Http响应body对应的类型即可，默认会使用fastjson2反序列化Http响应body的值为该类型对象。

```java
@HttpApi(url = "http://localhost:8080")
interface UserHttpApi {
    
   @GetHttpInterface("/getUser")
   BaseRsp<String> getUser(@QueryPar("name") String param,@HeaderPar("userId") Integer id);
    
   @PostHttpInterface("/addUser")
   BaseRsp<Add4DTO> addUser(@BodyJsonPar Add4DTO req);
   
}
```

@QueryPar 表示将参数值放到Http请求的查询参数内

@HeaderPar    表示将参数值放到Http请求的请求头里

@BodyJsonPar 表示将参数值放到Http请求body内，并且content-type是application/json


1、getUser方法最终构建的Http请求报文为
```
GET http://localhost:8080/getUser?name=param
Header:
    userId: id
```
 
 
2、addUser最终构建的Http请求报文为 
```
        POST:  http://localhost:8080/addUser 
        Header: 
            Content-Type:   application/json
        Body:
            {"id":1,"name":"jay"}
```



## 2.3、声明定义的HttpAPI的包扫描路径

在Spring的配置类上 使用@UniAPIScan去配置包扫描的路径，这样就会自动为标记了@HttpApi注解的接口生成代理对象并且注入到Spring容器中，之后只需要像使用Spring的其他bean一样，依赖注入使用即可
```java

/**
 *  httApi的包扫描路径
 */
@UniAPIScan("com.burukeyou.demo.api")
@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class,args);
    }
}

```

比如刚才定义的UserHttpApi， 正常@Autowired依赖注入使用即可

```java
@Service
class UserAppService {
    
    @Autowired
    private UserHttpApi userHttpApi;
    
    public void doSomething(){
        userHttpApi.getUser("jay",3);
    }
} 

```
# 3、功能介绍

##  3.1 @HttpApi注解
用于标记接口上，该接口上的方法会被代理，指定自定义的Http代理逻辑， 也可配置请求的url路径、配置自定义的Http客户端、json序列化方法、xml序列化方式等等。


## 3.2 @HttpInterface注解
用于配置一个接口的参数，包括请求方式、请求路径、请求头、请求cookie、请求查询参数等等

并且内置了以下请求方式的@HttpInterface，不必再每次手动指定请求方式
- @PostHttpInterface
- @PutHttpInterface
- @DeleteHttpInterface
- @GetHttpInterface

```java
    @PostHttpInterface(
            // 接口url,  支持配置环境变量占位符
            url="http://localhost" ,
            // 请求路径,  支持配置环境变量占位符
            path = "/getUser",
            // 请求头,  value支持配置环境变量占位符
            headers = {"clientType=sys-app","userId=99","appId=${channel.appId}"},
            // url查询参数 ,  value支持配置环境变量占位符
            params = {"name=周杰伦","age=1","appId=${channel.appId}"},
            // url查询参数拼接字符串
            paramStr = "a=1&b=2&c=3&d=哈哈&e=%E7%89%9B%E9%80%BC",
            // cookie 字符串
            cookie = "name=1;sessionId=999"，
            // 请求体格式. 如果使用了 @Par注解标记请求体不需要手动指定
            contentType= "appliaction/json;chartset=utf-8"
    )
    BaseRsp<String> getUser();
```

这些@HttpInterface注解上的参数建议配置写死的固定的参数或者环境变量参数，如果需要动态的传参。 请重写具体的 HttpApiProcessor#postBeforeHttpRequest 针对不同渠道做不同的调用前传参或者修改覆盖， 具体见下文.  


##  3.3 各种@Par注解
以下各种Par后缀的注解，主要用于方法参数上，用于指定在发送请求时将参数值放到Http请求体的哪部分上。
为了方便描述，下文的普通值就是表示String，基本类型、基本类型的包装类型等类型


### 3.3.1 @QueryPar注解
标记Http请求url的查询参数

支持以下方法参数类型的标记: 普通值、普通值集合、对象、Map 

```java
    @PostHttpInterface
    BaseRsp<String> getUser(@QueryPar("id")  String id,  //  普通值   
                            @QueryPar("ids") List<Integer> idsList, //  普通值集合
                            @QueryPar User user,  // 对象
                            @QueryPar Map<String,Object> map); // Map

    
```

如果类型是普通值或者普通值集合需要手动指定参数名，因为是当成单个查询参数传递
如果类型是对象或者Map是当成多个查询参数传递，字段名或者map的key名就是参数名，字段值或者map的value值就是参数值。


### 3.3.2 @PathPar注解
标记Http请求路径变量参数，仅支持标记普通值类型

```java
    @PostHttpInterface("/getUser/{userId}/detail")
    BaseRsp<String> getUser(@PathPar("userId")  String id);  //  普通值
```


### 3.3.3 @HeaderPar注解
标记Http请求头参数

支持以下方法参数类型： 对象、Map、普通值

```java
    @PostHttpInterface
    BaseRsp<String> getUser(@HeaderPar("id")  String id,  //  普通值   
                            @HeaderPar User user,  // 对象
                            @HeaderPar Map<String,Object> map); // Map

    
```

如果类型是普通值类型需要手动指定参数名，当成单个请求头参数传递


### 3.3.4 @CookiePar注解
用于标记Http请求的cookie请求头

支持以下方法参数类型: Map、Cookie对象、字符串


```java
    @PostHttpInterface
    BaseRsp<String> getUser(@CookiePar("id")  String cookiePar,  //   普通值 （指定name）当成单个cookie键值对处理
                            @CookiePar String cookieString,  //  普通值 （不指定name），当成完整的cookie字符串处理
                            @CookiePar com.burukeyou.uniapi.http.support.Cookie cookieObj,  // 单个Cookie对象 
                            @CookiePar List<com.burukeyou.uniapi.http.support.Cookie> cookieList // Cookie对象列表
                            @CookiePar Map<String,Object> map); // Map

    
```

如果类型是字符串时，当指定参数名时，当成单个cookie键值对处理，
如果不指定参数名当成完整的cookie字符串处理比如a=1;b=2;c=3
如果是Map当成多个cookie键值对处理。
如果类型是内置的 `com.burukeyou.uniapi.http.support.Cookie`对象当成单个cookie键值对处理



### 3.3.5 @BodyJsonPar注解
用于标记Http请求体内容为json形式: 对应content-type为 application/json

支持以下方法参数类型: 对象、对象集合、Map、普通值、普通值集合


```java
    @PostHttpInterface
    BaseRsp<String> getUser(@BodyJsonPar  String id,                //  普通值
                            @BodyJsonPar  String[] id               //  普通值集合
                            @BodyJsonPar List<User> userList,       // 对象集合
                            @BodyJsonPar User user,                  // 对象
                            @BodyJsonPar Map<String,Object> map);    // Map
```

序列化和反序列化默认用的是fastjson，所以如果想指定别名，可以在字段上标记 @JSONField 注解取别名.

 @BodyJsonPar如果不指定参数名 则参数值会被当成整个最终的http请求body去发送。 
@BodyJsonPar如果指定参数名， 比如 `@BodyJsonPar("name")` ，然后会被自动处理成json格式  `{"name":"实际参数值"}`， 可以有多个并且会自动将多个body合并成一个body。 并且参数名可以是具体的json路径， 这样就会生成深层次的json结构.  比如 `@BodyJsonPar("$.bbq.kk.age")`,  会被自动处理成json格式
 `{"bbq":{"kk":{"user":"实际参数值"}}}`,  下面是具体案例：


```java
 public class Add4DTO {
    private Long id;
    private String name;
 }

    @PostHttpInterface("/user-web/add4")
    BaseRsp<Add4DTO> add42(@BodyJsonPar Add4DTO req,
                           @BodyJsonPar("sex") String sex,
                           @BodyJsonPar("$.bbq.kk.user") Integer userAge);

```

这个方法在使用时，会依次对 req、sex、age三个参数进行序列化分别得到以下三个json格式
req参数:    `{"id":"1',"name":"jay"}`
sex参数:   `{"sex": "男"}`
userAge参数:    `{"bbq":{"kk":{"user": 35}}}`

然后会进行合并成一个json变成

```json
{
    "name": "jay",
    "id": 1,
    "sex": "男",
    "bbq": {
        "kk": {
            "user": "999"
        }
    }
}
```


### 3.3.6 @BodyTextPar
用于标记Http请求体内容为text文本形式: 对应content-type为 test/plain

支持以下方法参数类型: Object 

会调用Object.toString() 转成字符串进行传输，请确保这这是你期望的格式

```java
    @PostHttpInterface
    BaseRsp<String> getUser(@BodyTextPar  String id);  
```


### 3.3.7 @BodyFormPar注解
用于标记Http请求体内容为普通表单形式: 对应content-type为 application/x-www-form-urlencoded

支持以下方法参数类型： 对象、Map、普通值


```java
    @PostHttpInterface
    BaseRsp<String> getUser(@BodyFormPar("name") String value,         //  普通值
                            @BodyFormPar User user,                   // 对象
                            @BodyFormPar Map<String,Object> map);    // Map
```

如果类型是普通值类型需要手动指定参数名，当成单个请求表单键值对传递


### 3.3.8 BodyMultiPartPar注解
用于标记Http请求体内容为复杂形式: 对应content-type为 multipart/form-data

支持以下方法参数类型: 对象、Map、普通值、File对象、InputStream、byte[],   HttpFile


```java
    @PostHttpInterface
    BaseRsp<String> getUser(@BodyMultiPartPar("name") String value,         //  单个表单文本值
                            @BodyMultiPartPar("userImg") byte[] value1,         //  单个表单-文件二进制
                            @BodyMultiPartPar("logoImg") InputStream value2,      //  单个表单-文件流
                            @BodyMultiPartPar("logoImg2") File value2,      //  单个表单-文件对象
                            @BodyMultiPartPar User user,                   // 对象
                            @BodyMultiPartPar Map<String,Object> map, // Map
                            @BodyMultiPartPar HttpFile file)      // 
```

如果参数类型是普通值或者文件类型（包含File、InputStream、byte[]），当成单个表单键值对处理，需要手动指定参数名。
如果参数类型是对象或者Map，当成多个表单键值对处理。 如果字段值或者map的value参数值是文件类型，则自动当成是文件表单字段传递处理. 

@BodyMultiPartPar 支持指定上传的表单key 和 上传的文件名。 
HttpFile 是内置提供的一个文件对象，支持动态指定上传文件名不必写死在@BodyMultiPartPar上


### 3.3.9 @BodyBinaryPar注解
用于标记Http请求体内容为二进制形式: 对应content-type为 application/octet-stream

支持以下方法参数类型: InputStream、File、InputStreamSource、byte[]

```java
    @PostHttpInterface
    BaseRsp<String> getUser(@BodyBinaryPar InputStream value,         
                            @BodyBinaryPar File user,                   
                            @BodyBinaryPar InputStreamSource map);    
```

### 3.3.10 @BodyXmlPar注解
用于标记Http请求体内容为XML形式: 对应content-type为 application/xml

支持以下方法参数类型:  自定义类
```java
    @PostHttpInterface
    BaseRsp<String> getUser(@BodyXmlPar UserInfoReq req);    
```

默认使用的是jaxb去进行XML序列化， 如果是JDK9以上版本需要手动引入 jaxb依赖， JDK8则可忽略

```xml

    <dependency>
      <groupId>javax.xml.bind</groupId>
      <artifactId>jaxb-api</artifactId>
      <version>2.3.1</version>
    </dependency>
```


### 3.3.11 @ComposePar注解
这个注解本身不是对Http请求内容的配置，仅用于标记一个对象，然后会对该对象内的所有标记了其他@Par注解的字段进行嵌套解析处理，
目的是减少方法参数数量，支持都内聚到一起配置

支持以下方法参数类型:  自定义对象

```java
    @PostHttpInterface
    BaseRsp<String> getUser(@ComposePar UserReq req);    
```

比如UserReq里面的字段可以嵌套标记其他@Par注解，具体支持的标记类型和逻辑与前面一致
```java
class UserReq {

    @QueryPar
    private Long id;

    @HeaderPar
    private String name;

    @BodyJsonPar
    private Add4DTO req;

    @CookiePar
    private String cook;
}
```


## 3.4 拿到原始的Http响应信息
HttpResponse表示Http请求的原始响应对象，如果业务需要关注拿到完整的Http响应，只需要在方法返回值包装返回即可。
如下面所示，此时`HttpResponse<Add4DTO>`里的泛型Add4DTO才是代表接口实际返回的响应内容，后续可直接手动获取

```java
    @PostHttpInterface("/user-web/get")
    HttpResponse<Add4DTO> get();
```

通过它我们就可以拿到响应的Http状态码、响应头、响应cookie等等，当然也可以拿到我们的响应body的内容通过getBodyResult方法

## 3.5 下载文件接口对接
对于若是下载文件的类型的接口，可将方法返回值的body类型定义为 `byte[]`、`File`、`InputStream` 的任意一种即可，这样就可以拿到下载后的文件。

- `byte[]`: 表示下载的文件内容以二进制形式返回，如果是大文件请谨慎处理，因为会存放在内存中

- `File`:  表示下载的文件内容以File对象返回，这时文件已经被下载到了本地磁盘

- `InputStream`: 表示下载的文件内容以输入流的形式返回，这时文件其实还没被下载到客户端，调用者可以自行读取该输入流进行文件的下载

```java
  @GetHttpInterface("/user/download")
  byte[]  downloadUser();
  
  @GetHttpInterface("/user/download")
  File downloadUser();
  
  @GetHttpInterface("/user/download")
  InputStream downloadUser();
```

## 3.6 HttpApiProcessor 生命周期钩子
HttpApiProcessor表示是一个发送和响应和反序列化一个Http请求接口的各种生命周期钩子，开发者可以在里面自定义编写各种对接逻辑。 支持配置到  @HttpApi注解 或者 具体的@HttpInterface注解上， 在调用时就会拿到这个对象去执行自定义的钩子（这个对象如果Spring容器存在则从容器拿，如果不存在则会手动new一个请确保有无参构造）

目前提供了8种钩子,执行顺序流程如下:

```

                  postBeforeHttpRequest                (请求发送前)在发送请求之前，对Http请求进行二次处理
                         |
                         V
                postBeforeSendHttpRequest              (请求发送前) 请求真正发送前回调
                         ｜
                         V
                  postSendingHttpRequest                (请求发送时)在同步Http请求发送时回调处理 
                         |
                         V
                   postAfterHttpResponse               （请求之后）发送请求后，不管成功还是失败都会回调此方法
                         |
                         V
               postAfterHttpResponseBodyString          (请求响应后)对响应body文本字符串进行后置处理
                         |
                         V
           postAfterHttpResponseBodyStringDeserialize  （请求响应后） 对响应body字符串自定义反序列化后置处理
                         |
                         V
              postAfterHttpResponseBodyResult           (请求响应后)对响应body反序列化后的结果进行后置处理
                         |
                         V
              postAfterMethodReturnValue                (请求响应后)对代理的方法的返回值进行后置处理，类似aop的后置处理
```



1、`postBeforeHttpRequest: `可在发送http请求之前对请求体进行二次处理，比如加签之类

2、`postBeforeSendHttpRequest：` 可在真正发送请求前进行回调处理，比如修改请求信息、执行自定义逻辑

3、`postSendHttpRequest:    ` 同步Http请求发送时会回调该方法，可以在该方法执行自定义的发送逻辑， 注意如果是异步请求不会回调此方法。

4、`postAfterHttpResponse：`  发送请求后，不管成功还是失败都会回调此方法， 如果失败会返回异常信息，没有异常信息则为成功.  建议在此处打印请求的日志、耗时、和执行情况

5、`postAfterHttpResponseBodyString`：   Http请求响应后，对响应body字符串进行进行后置处理，比如如果是加密数据可以进行解密，修改返回的json结构，移除无用字段。

6、`postAfterHttpResponseBodyStringDeserialize`:   对响应body字符串进行反序列化， 默认框架自动处理， 也可覆盖实现自定义逻辑

7、`postAfterHttpResponseBodyResult：`   Http请求响应后，对响应body反序列化后的对象进行后置处理，比如填充默认值之类

8、`postAfterMethodReturnValue：`    Http请求响应后，对代理的方法的返回值进行后置处理，类似aop的后置处理


方法参数介绍： 
- UniHttpRequest: 表示此次Http请求的请求体，包含请求url，请求头、请求方式、请求cookie、请求体、请求参数等等。
- UniHttpResponse： 表示此次Http请求的响应信息
- HttpApiMethodInvocation: 继承自MethodInvocation， 表示被代理的方法调用上下文，可以拿到被代理的类，被代理的方法，被代理的HttpAPI注解、HttpInterface注解等信息


## 3.7 配置自定义的Http客户端
如果要自定义全局的Okhttp客户端,实现 `GlobalOkHttpClientFactory接口`并注入spring的bean即可

```java
@Component
public class MyGlobalOkHttpClientFactory implements GlobalOkHttpClientFactory {
    private  final OkHttpClient client;

    public MyGlobalOkHttpClientFactory() {
        this.client = new OkHttpClient.Builder()
                .readTimeout(50, TimeUnit.SECONDS)
                .writeTimeout(50, TimeUnit.SECONDS)
                .connectTimeout(10, TimeUnit.SECONDS)
                .connectionPool(new ConnectionPool(20,10, TimeUnit.MINUTES))
                .build();
    }
    
    @Override
    public OkHttpClient getHttpClient() {
        return client;
    }
}

```

@HttpApi也可自定义的不同Okhttp客户端， 可以实现OkHttpClientFactory接口并注入Spring，然后在@HttpApi注解上指定该实现类即可。
比如
```java
@Component
public class UserChannelOkHttpClientFactory implements OkHttpClientFactory {
    private  final OkHttpClient client;

    public UserChannelOkHttpClientFactory() {
        this.client = new OkHttpClient.Builder()
                .readTimeout(50, TimeUnit.SECONDS)
                .writeTimeout(50, TimeUnit.SECONDS)
                .connectTimeout(10, TimeUnit.SECONDS)
                .connectionPool(new ConnectionPool(20,10, TimeUnit.MINUTES))
                .build();
        log.info("UserChannelOkHttpClientFactory client:{}",client);
    }
    
    @Override
    public OkHttpClient getHttpClient() {
        return client;
    }
}
```

然后在配置到@HttpApi的httpClient属性即可
```java
@HttpApi(httpClient = UserChannelOkHttpClientFactory.class)
interface UserServiceApi {
    
}
```


## 3.8 接口超时配置
自定义HttpClient虽然可以配置超时时间，但是无法针对每个接口做不同的超时配置。
这时需要使用  @HttpCallCfg 注解来针对每个接口进行配置

```java
    @PostHttpInterface
    @HttpCallCfg(callTimeout = 3000, //  整个接口调用的超时时间
                    connectTimeout = 3000, // 进行握手连接的超时时间
                    writeTimeout = 3000,  // 进行写数据到服务端的超时时间
                    readTimeout = 3000)  // 从服务器读数据的超时时间
    BaseRsp<String> getUser();    
```

## 3.9 响应体json字符串自动拆包处理

如果json响应存在很多类似如下的json字符串的字段, 则在反序列化的时候只能用String来接收，而不是具体的对象， 这样就需要我们手动反序列化极其麻烦（当然你也可以实现HttApiProcessor.postAfterHttpResponseBodyString方法去统一处理），但是UniHttp还是提供了自动化功能，让你更“懒”

```json
{
  "son": "{\"detail\":\"{\\\"level\\\":\\\"三年级\\\",\\\"count\\\":3}\"}",
  "id": 1,
  "nums": "[1,2,3,4]",
  "users": "[{\"name\":\"zs01\"},{\"name\":\"zs02\"}]",
  "info": "{\"orderNo\":\"12345\"}",
  "configs": [
    {
      "detail": "{\"id\":3}"
    },
    {
      "detail": "{\"id\":4}"
    }
  ]
}
```

为了能更好反序列化成我们需要的对象类型，可按如下方式进行配置需要进行转化的json字段路径，该路径的json字符串会被自动解析为json对象

```java
    // jsonPathUnPack 配置需要进行转换的json路径
    @PostHttpInterface(path = "/user-web/del05")
    @HttpResponseCfg(jsonPathUnPack =  {"$.bbq","$.nums","$.configs[*].detail","$.id","$.info","$.users","$.son","$.son.detail"})
    String del05();
```

经过上述配置后，则上面的原始json字符串会被处理成下面这样，  这样你只需要定义对应的类进行反序列化接收即可

```json
{
    "configs":[
        {"detail":{"id":3}},
        {"detail":{"id":4}}
    ],
    "son":{"detail":{"level":"三年级","count":3}},
    "id":1,
    "nums":[1,2,3,4],
    "users":[
        {"name":"zs01"},
        {"name":"zs02"}
    ],
    "info":{"orderNo":"12345"}
}

```

## 3.10  Https单双向认证配置
UniHttp提供了 `@SslCfg `注解，支持配置SSL的证书、keyStore、使用的加密套件、协议版本，以及支持`单向`和`双向`的SSL认证配置。   并且无论是证书和keyStore都支持配置文件内容或者文件路径。 `并且该注解的所有属性值都支持配置成环境变量`

该注解可配置到具体接口类上，自定义的@HttpApi注解上、方法上等等 . 比如

```java
// 具体HttpApi接口类上
@SslCfg 
@HttpApi
interfacte UserSeviceAPi{
}

// 方法上 
 @GetHttpInterface("/ssl-web/get01")
 @SslCfg 
 BaseRsp<String> get01(@QueryPar("name") String name);

// 自定义的@HttpApi注解上
@HttpApi
@SslCfg 
public @interface MyHttpApi {

}
```

### 3.10.1 单向认证
单向认证支持直接配置 证书certificate 或者 keysotre。 并且支持配置成文件路径、或者文件base64内容 ,  会动态识别和取值。

配法1、使用证书文件配置信任证书:
```java
// 方式1） 配置证书文件的内容
@SslCfg(trustCertificate = "信任证书文件的base64内容")

// 方式2） 配置证书文件的路径
@SslCfg(trustCertificate = "classpath:ssl/server.crt")

// 方式3）配置证书的环境变量，从环境变量取值. 
// 请确保配置了该环境变量为证书文路径件或者证书内容
@SslCfg(trustCertificate = "${channel.mtuan.ssl.cert}")

```

配法2、没有证书文件，也可以使用keystore文件配置信任证书. 

```java
@SslCfg(
    // 配置keystore文件路径 （当前同上也可配置文件base64内容、或者环境变量）
	trustStore = "classpath:ssl/server01.p12",
	// keyspre文件类型。 在jdk8不配默认是 jks . 而在jdk11默认是 PKCS12
	trustStoreType="PKCS12",
	// keystore文件密码
	trustStorePassword = "文件密码"
)
```

配法3、如果你啥证书也没有，也可以配置直接关闭SSL验证。



```java
@SslCfg(
    // 关闭信任证书校验、会信任所有证书  
	closeCertificateTrustVerify=true,
	// 关闭域名校验，信任所有域名。  否则会校验证书SAN或者CN
	closeHostnameVerify=true
)
```


### 3.10.2  双向认证
双向认证相比单向认证需要多提供一个keystore文件并且里面包含客户端自己私钥和公钥证书， 所以信任证书的配置此处不再描述，同单向认证一致。

配法1、分别配置 证书和私钥
```java
@SslCfg(
        // 客户端的公钥证书    （当前同上也可配置文件base64内容、或者环境变量）
        certificate = "classpath:ssl/client.crt",
        // 客户端的私钥文件      （当前同上也可配置文件base64内容、或者环境变量）
        certificatePrivateKey = "classpath:ssl/client.key"
)
```


配法2、如果已经放到keysotre文件里也可以直接配置keystore文件
```java
@SslCfg(
        // keystore文件路径    （当前同上也可配置文件base64内容、或者环境变量）
        keyStore = "classpath:ssl2/ca_client.pkcs12",
        // keyspre文件类型。 在jdk8不配默认是 jks . 而在jdk11默认是 PKCS12
        keyStoreType = "PKCS12",
        // keystore文件密码
        keyStorePassword = "文件密码",
        // 使用的key条目， 如果不配置默认使用第一个密钥条目。
        keyAlias = "key条目别名",
        // key条目密码
        keyPassword = "key条目密码"
)
```


### 3.10.3 自定义HttpClient时配置处理
如果说提供的 @SslCfg配置注解满足不了，也可通过自定义使用的OkHttpClient在里面加载SSL协议的逻辑， 这个不再描述具体看其官网。


## 3.11 忽略某些HttpApiProcessor钩子
当我们类上配置了自定义的HttpApiProcessor钩子时默认会对该类的所有接口方法生效，如果说想要指定某些方法不执行该 HttpApiProcessor钩子 或者 具体的钩子方法， 可以通过@FilterProcessor注解 可以配置

配置代码举例：

```java
// 在类上指定了自定义的处理器MyHttpApiProcessor
@HttpApi(processor=MyHttpApiProcessor)
public interface WeatherServiceApi {

	// 配置此接口不走 HttpApiProcessor的所有回调钩子
    @FilterProcessor(ignoreAll = true)
    @PostHttpInterface(path = "/mtuan/weather/getToken")
    HttpResponse<String> getToken(@);
	   
	// 配置此接口不走 HttpApiProcessor#postSendingHttpRequest 钩子逻辑
    @FilterProcessor(ignoreSending = true)
    @PostHttpInterface(path = "/mtuan/weather/getToken")
    HttpResponse<String> getToken(@);

	// 配置此接口不走 HttpApiProcessor的所有发送请求前钩子
    @FilterProcessor(excludeMethods = ProcessorMethod.LIST_BEFORE_METHOD)
    @PostHttpInterface(path = "/mtuan/weather/getToken")
    HttpResponse<String> getToken();

}
```


## 3.12 异步接口 Future模式
支持将接口配置成异步接口，当服务端处理时间很长时`避免请求超时`， 也能防止本地阻塞大量线程，提高吞吐量。

想要将接口配置成异步接口很简单，只需要在 @HttpInterface注解上的async字段配置为true即可

例子： 

```java
    @PostHttpInterface(path = "/user-web/del04",
                       async = true  // 配置成异步接口)
    void add();

```


如果不关心异步接口的结果，方法返回值像上面定义成void即可， 如果说要拿到异步接口的结果， 可将方法返回值定义成 Future 或者 CompletableFuture 都可。 推荐使用  CompletableFuture的whenComplete方法去拿到异步接口的结果，这样也不会阻塞当前线程。 如果直接使用  CompletableFuture.get方法拿结果，其实就相当于同步接口了。

例子：

```java
    // 
    @PostHttpInterface(path = "/user-web/del04",
                       async = true  // 配置成异步接口)
    Future<UserInfo> getUser();
    
    // 
    @PostHttpInterface(path = "/user-web/del04",
                       async = true  // 配置成异步接口)
    CompletableFuture<SystemInfo> getSystem();

```


## 3.13 自定义json序列化方式
在序列化请求体和反序列化响应体默认使用的是 fastjson2.    如果想要修改其他序列化方式。可以实现 JsonSerializeConverter 接口，并配置到 @HttpApi注解上

自定义json序列化逻辑

```java
@Component
public class MyJsonSerializeConverter implements JsonSerializeConverter {

    @Override
    public String serialize(Object object) {
        return com.alibaba.fastjson2.JSON.toJSONString(object);
    }

    @Override
    public Object deserialize(String json, Type type) {
        return com.alibaba.fastjson2.JSON.parseObject(json, type);
    }

}

```

配置到@HttpApi注解上

```java
@HttpApi(jsonConverter = MyJsonSerializeConverter.class)
interface UserAPI {

}
```

## 3.14 自定义XML序列化方式
在序列化请求体和反序列化响应体默认使用的是 jaxb.    如果想要修改其他序列化方式。可以实现 XmlSerializeConverter 接口，并配置到 @HttpApi注解上

自定义XML序列化逻辑

```java
@Component
public class MyXMLSerializeConverter implements XmlSerializeConverter {

    @Override
    public String serialize(Object object) {
        // todo 
    }

    @Override
    public Object deserialize(String json, Type type) {
       // todo 
    }

}

```

配置到@HttpApi注解上

```java
@HttpApi(xmlConverter = MyXMLSerializeConverter.class)
interface UserAPI {

}
```


## 3.15 数据绑定模型与映射
`@ModelBinding注解 `用于标记在请求和响应对象上面， 会自动解析该对象的所有字段， 如果字段包含指定的相关注解会自动执行相关数据绑定逻辑，减少手动传递。 目前支持 `@Value、@JsonPathMapping` 绑定

### 3.15.1   环境变量绑定- @Value 
`@Value`  注解是Spring中自动填充环境变量的注解， 但是只有该类注入到容器在会生效， 而`@ModelBinding` 会延续这种功能， 每次在请求发送和响应时自动填充环境变量。  `@ModelBinding注解`支持标记在方法参数上、方法上、以及Class类上 都会生效

假设有以下请求参数类  
```java
import org.springframework.beans.factory.annotation.Value;

// @ModelBinding  标记为需要进行数据绑定
class UserDTO {
   // 配置环境变量的值
   @Value("${channel.appId}")
   private String appId;
}
```

将@ModelBinding 标记在需要进行自动数据绑定的请求参数上，就会执行自动绑定逻辑.  如果不想每个参数都指定@ModelBinding， 也可直接在UserDTO类上标记， 见上面UserDTO类代码
```java
    @PostHttpInterface("/user-web/add4")
    BaseRsp<Add4DTO> add4(@ModelBinding @BodyJsonPar UserDTO req，
    				      @ModelBinding @QueryPar    UserDTO req2);
```

同理响应数据也支持标记@ModelBinding， 但是只需标记在方法上， 会对方法的返回值进行数据绑定。 这里方法返回值是指响应体body反序列化后的值UserDTO比如而非广义上指的方法返回值HttpResponse<UserDTO> 之类

```java
   // 会对 返回值UserDTO进行数据绑定
   @PostHttpInterface("/user-web/add4")
   @ModelBinding
   UserDTO get05();

   // 会对 返回值UserDTO进行数据绑定, 而非HttpResponse
   @PostHttpInterface("/user-web/add4")
   @ModelBinding
   HttpResponse<UserDTO> get05();

   // 会对 返回值UserDTO进行数据绑定, 而非Future
   @PostHttpInterface("/user-web/add4")
   @ModelBinding
   Future<UserDTO> get05();
   
```


### 3.15.2   参数映射绑定-  @JsonPathMapping
此该注解仅对 json格式请求体和json格式响应体生效，  该 注解@JsonPathMapping 用于 json路径的参数映射， 实现json的结构和我们定义的类结构不一致的的序列化和反序列化的功能。 `可以理解为 @JSNOField 注解指定别名进行序列化和反序列化的 升级版`。  只不过这个`别名`可以是一个json路径 。 基于该注解可以做请求体结构和 响应体的结构的映射转换。 实现扁平化参数、标准化参数、提取自己需要的参数等功能


@JsonPathMapping 标记在`请求体`和`响应体`时会有不同的功效， 具体如下：

1、标记在请求体类的字段上时：

```java

public class StuJsonReq {
	private Integer id;

	@JsonPathMapping("$.user.name")
    private String name;
}

```

@ModelBinding 标记需要进行数据绑定的参数上面。
```java
    @PostHttpInterface(path = "/xxxx")
    void get06(@ModelBinding @BodyJsonPar StuJsonReq req);
```

这样在发送请求时， StuReq 实际被序列化的结构就是 下面
```json
{
	"id":1
	"user": {"name":"jay"}
}
```
而非传统的
```json
{
	"id":1
	"name":"jay"
}
```

<mark>说白就是序列化指定别名，只是这个别名可以是json路径</mark>

2、标记在响应体类的字段上时：

假设有如下响应类

```java

public class StuJsonRsp {
	private Integer id;

	@JsonPathMapping("$.user.name")
    private String name;
}

```

@ModelBinding 标记需要对返回值进行数据绑定
```java
    @PostHttpInterface(path = "/xxxx")
    @ModelBinding 
    StuJsonRsp get06();
```


这时会将 响应体json的 $.user.name 路径的值反序列化给到StuJsonRsp的name字段。

即如下响应体是能够成功反序列化成 StuJsonRsp。
```json
{
	"id":1
	"user": {"name":"jay"}
}
```


3、标记在方法返回值上：
@JsonPathMapping 也支持标记在方法返回值上， 这样该json路径的值 会作为最终的响应的json字符串去进行反序列化成为方法返回值， 相当于只提取某一个json进行反序列化


```java
	   @PostHttpInterface(path = "/user-web/del05")
	   @JsonPathMapping("$.data")
	   StuDTO get04();
  ```

如原始返回结构是如果，如果我们只想要 $.data的数据，就可以使用 @JsonPathMapping("$.data")进行配置。  
```json
{
  "requestTime":""
  "data":{"name":"jay","age":3}
}
```

### 3.15.3   嵌套模型绑定
如果需要绑定的模型存在嵌套层级，需要进行二次绑定标记，不然不会处理。
比如假设以下模型对象BaseResult,  需要对info字段和data字段里面的字段也进行数据绑定， 则需要在字段上面标记 `@ModelBinding`注解， 这样就会对里面的字段进行数据绑定
```java
@Getter
@Setter
public class BaseResult<R> {

    @JsonPathMapping("$.info.orderNo")
    private int[] nums333;

    @ModelBinding
    private UserInfo info;
    
    @ModelBinding
    private R data;
}

public class UserInfo{

	@JsonPathMapping("$.info.orderNo")
    private String name2;

}

```



## 3.16   重试功能

UniHttp内部实现了两种重试机制，一种是简单的同步重试机制， 底层原理就是 `for循环 + sleep`去重试,   另一种重试机制是一个高吞吐量的异步重试机制， 底层原理是基于我的另一个重试框架[FastRetry](https://github.com/burukeYou/fast-retry)实现。 这两种重试机制机制分别配套了两个`重试注解@HttpRetry` 和 `@HttpFastRetry`, 下面分别介绍如何使用。

### 3.16.1 @HttpRetry 使用
这是一个简单的同步重试机制， 如果整个重试任务能在较短时间内能结束 并且也不需要太多的重试策略和逻辑则可以使用

```java
   // 配置最大重试次数为3， 当发生任意异常时，在1000毫秒后进行重试，
   @HttpRetry(maxAttempts = 3,delay = 1000)
    BaseRsp<String > getUser1(@QueryPar("key") String value);

   // 配置最大重试次数为4，当发送IoException时，在5000毫秒后进行重试
    @HttpRetry(maxAttempts = 4,delay = 5000, include = IoException.class)
    BaseRsp<String > getUser2(@QueryPar("key") String value);
```

- maxAttempts：  最大重试次数
- delay： 重试的间隔时间（毫秒）
- include：  发生指定异常才重试， 不指定默认所有异常都会进行重试


### 3.16.2 @HttpFastRetry 使用

该机制基于异步重试框架[FastRetry](https://github.com/burukeYou/fast-retry)实现， 所以需要引入 FastRetry的核心包依赖(0.3.2版本及以上)

```xml
    <dependency>
      <groupId>io.github.burukeyou</groupId>
      <artifactId>fast-retry-core</artifactId>
      <version>0.3.2</version>
    </dependency>
```

**1、简单使用**
```java
    // 配置最大重试次数为3，当发生任意异常时，在2000毫秒后进行重试，
    @HttpFastRetry(maxAttempts = 3,delay = 2000)
    BaseRsp<String > get1(@QueryPar("key") String value);

   // 配置最大重试次数为4，当发送IoException时，在5000毫秒后进行重试
    @HttpFastRetry(maxAttempts = 4,delay = 5000, include = IoException.class)
    BaseRsp<String > getUser2(@QueryPar("key") String value);

```


**2、重试策略Policy使用**
@HttpFastRetry 的 policy参数支持指定不同的重试策略， 重试策略能够<mark>根据结果</mark>判断是否进行重试。 目前支持三种不同类型的重试策略： `HttpRetryResultPolicy`、`HttpRetryResponsePolicy`、`HttpRetryInterceptorPolicy`

注意上面说的`结果`是指 方法实际返回值的, 也就是Http响应Body反序列化后的对象,  下面三个接口的结果指的都是 UserInfo这个对象
```java
  @PostHttpInterface
  UserInfo getUser();
 
  @PostHttpInterface
  HttpResponse<UserInfo> getUser();

  @PostHttpInterface
  Future<UserInfo> getUser();
```



1、HttpRetryResultPolicy 和 HttpRetryResponsePolicy 的使用
这两个实际上是一样的，都是根据结果判断是否进行重试， 只是说后者方法参数能拿到更多的重试信息。

实现这两个策略接口
```java
   // 实现HttpRetryResultPolicy
    public static class MyPolicy1 implements HttpRetryResultPolicy<UserInfo> {
      //  当用户状态为处理中则继续重试
      // 返回true表示继续重试、返回false表示停止重试
        @Override
        public boolean canRetry(UserInfo info）{
        	return info.getStatus() == "处理中"
        }
    }

 // 实现HttpRetryResponsePolicy
   public static class MyPolicy2 implements HttpRetryResponsePolicy<UserInfo> {
      // 返回true表示继续重试、返回false表示停止重试
        @Override
        public boolean canRetry(ResultInvocation<UserInfo> arg）{.     
           // 获取结果
        	UserInfop info = arg.getBodyResult();
        	// 获取请求信息
        	UniHttpRequest request = invocation.getRequest();
			// 获取响应信息
            UniHttpResponse response = invocation.getResponse();
            // 获取当前执行次数
            long curExecuteCount = invocation.getCurExecuteCount();
  
  			// 当用户状态为处理中则继续重试
        	return info.getStatus() == "处理中"
        }
    }
```

接下来配置到注解上即可

```java
  // 直接配置到注解上的policy参数上
  @HttpFastRetry(maxAttempts = 4,policy = MyPolicy1.class)
  Future<UserInfo> get42(@QueryPar("key") String value);
  
  @HttpFastRetry(maxAttempts = 4,policy = MyPolicy2.class)
  Future<UserInfo> get42(@QueryPar("key") String value);

```


2、HttpRetryInterceptorPolicy策略
该策略则提供更加细粒度的重试控制， 包括每次重试前、重试成功后、重试失败后的控制

```java
    public static class MyPolicy3 implements HttpRetryInterceptorPolicy<UserInfo> {
      
      // 重试之前回调： 如果返回false则停止执行、否则继续执行
        @Override
        public boolean beforeExecute(UniHttpRequest uniHttpRequest, HttpRetryInvocation invocation) throws Exception {
            log.info("执行重试之前 当前执行次数:{}",invocation.getCurExecuteCount());
            HttpFastRetry httpFastRetry = invocation.getHttpFastRetry();
            return HttpRetryInterceptorPolicy.super.beforeExecute(uniHttpRequest, invocation);
        }

      // 重试发生异常时回调：  如果返回false则停止执行、否则继续执行
        @Override
        public boolean afterExecuteFail(Exception exception, UniHttpRequest uniHttpRequest, HttpRetryInvocation invocation) throws Exception {
            log.info("执行重试失败后 当前执行次数:{}",invocation.getCurExecuteCount());
            return HttpRetryInterceptorPolicy.super.afterExecuteFail(exception, uniHttpRequest, invocation);
        }

     // 重试成功后回调: 如果返回false则停止执行、否则继续执行
        @Override
        public boolean afterExecuteSuccess(UserInfo info, UniHttpRequest uniHttpRequest, UniHttpResponse uniHttpResponse, HttpRetryInvocation invocation) {
            log.info("执行成功后: {} 当前执行次数:{}", JSON.toJSONString(bodyResult),invocation.getCurExecuteCount());          
            // 如果为处理中继续执行重试
            return info.getStatus() == "处理中";
        }
    }
```

然后使用的话也是配置到注解上即可

```java
  // 直接配置到注解上的policy参数上
  @HttpFastRetry(maxAttempts = 4,policy = MyPolicy3.class)
  Future<UserInfo> get42(@QueryPar("key") String value);
```



3、多种配置方式
除了上面介绍的将策略配置到注解上， 还支持其他配置方式

1）： 配置到方法参数上, 在调用时再手动new匿名函数传递

```java
 @HttpFastRetry(maxAttempts = 4)
  Future<UserInfo> get43(@QueryPar("key") String value, HttpRetryResultPolicy<UserInfo> policy);
 
```

调用时匿名函数手动传递

```java
 xxx.get43（"value", userInfo ->  userInfo.getStatus()== "处理中"）
```



### 3.6.3 使用外部FastRetry框架
除了以上内置的重试机制， 也可以直接引入 我的另一个重试框架[FastRetry](https://github.com/burukeYou/fast-retry)来使用重试功能，具体见其文档。 在使用基本与 @HttpFastRetry一致，  区别就是@HttpFastRetry做了深度贴合以及回调一些关于Http相关的信息给到重试，  而FastRetry只是单纯根据方法调用进行重试。 






 




# 4、企业级渠道对接实战
案例背景：假设现在需要对接一个某天气服务的所有接口，需要在请求cookie带上一个token字段和sessionId字段， 这两个字段的值需要每次接口调用前先手动调渠道方的一个特定的接口申请获取，token值在该接口返回值中返回，sessionId在该接口的响应头中返回
然后还需要在请求头上带上一个sign签名字段， 该sign签名字段生成规则需要用渠道方提供的公钥对所有请求体和请求参数进行加签生成。
然后还需要在每个接口的查询参数上都带上一个渠道方分配的客户端appId。

## 4.1 在application.yml中配置我们对接渠道方的信息

```yaml
channel:
  mtuan:
    # 请求域名
    url: http://127.0.0.1:8999
    # 分配的渠道appId
    appId: UUU-asd-01
    # 分配的公钥
    publicKey: fajdkf9492304jklfahqq
```

## 4.2、自定义该渠道方的HttpAPI注解
假设现在对接的是某团，所以叫@MTuanHttpApi吧，然后需要在该注解上标记@HttpApi注解，并且需要配置processor字段，需要去自定义实现一个HttpApiProcessor这个具体实现后续讲。
有了这个注解后就可以自定义该注解与对接渠道方相关的各种字段配置，当然也可以不定义。 注意这里url的字段是使用 @AliasFor(annotation = HttpApi.class)，
这样构建的UniHttpRequest中会默认解析填充要请求体，不标记则也可自行处理。

```java
@Inherited
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@HttpApi(processor = MTuanHttpApiProcessor.class)
public @interface MTuanHttpApi {

    /**
     * 渠道方域名地址
     */
    @AliasFor(annotation = HttpApi.class)
    String url() default "${channel.mtuan.url}";

    /**
     * 渠道方分配的appId
     */
    String appId() default "${channel.mtuan.appId}";
}

```
```java
@Slf4j
@Component
public class MTuanHttpApiProcessor implements HttpApiProcessor<MTuanHttpApi> {
    
}
```



## 4.3 对接接口
有了@MTuanHttpApi注解之后就可以开始对接接口了，比如假设有两个接口要对接。一个就是前面说的获取令牌的接口。 一个是获取天气情况的接口。
为什么getToken方法返回值是 `HttpResponse`, 这是UniHttp内置的原始Http响应对象，方便我们去拿到原始Http响应体的一些内容（比如响应状态码、响应cookie）。 
其中的泛型BaseRsp<TokenDTO>才是实际的Http响应体反序列化后的内容。 而getCityWeather方法没有使用HttpResponse包装,
BaseRsp<WeatherDTO>只是单纯Http响应体反序列化后的内容，这是两者的区别。 后面会介绍 `HttpResponse`，其实大部份接口是不关注HttpResponse的可以不用去配置。

```java
@MTuanHttpApi
public interface WeatherApi {
    
    /**
     * 根据城市名获取天气情况
     */
    @GetHttpInterface("/getCityByName")
    BaseRsp<WeatherDTO> getCityWeather(@QueryPar("city") String cityName);

    /**
     *  根据appId和公钥获取令牌
     */
    @PostHttpInterface("/getToken")
    HttpResponse<BaseRsp<TokenDTO>> getToken(@HeaderPar("appId") String appId, @HeaderPar("publicKey")String publicKey);

}

```


## 4.4、自定义HttpApiProcessor
在之前我们自定义了一个@MTuanHttpApi注解上指定了一个MTuanHttpApiProcessor，接下来我们去实现他的具体内容为了实现我们案例背景里描述的功能


```java
@Slf4j
@Component
public class MTuanHttpApiProcessor implements HttpApiProcessor<MTuanHttpApi> {

    /**
     *  渠道方分配的公钥
     */
    @Value("${channel.mtuan.publicKey}")
    private String publicKey;

    @Value("${channel.mtuan.appId}")
    private String appId;

    @Autowired
    private Environment environment;
    
    @Autowired
    private WeatherApi weatherApi;

    /** 实现-postBeforeHttpMetadata： 发送Http请求之前会回调该方法，可对Http请求体的内容进行二次处理
     *
     * @param uniHttpRequest              原来的请求体
     * @param methodInvocation          被代理的方法
     * @return                          新的请求体
     */
    @Override
    public UniHttpRequest postBeforeHttpRequest(UniHttpRequest uniHttpRequest, HttpApiMethodInvocation<MTuanHttpApi> methodInvocation) {
        /**
         * 在查询参数中添加提供的appId字段
         */
        // 获取MTuanHttpApi注解
        MTuanHttpApi apiAnnotation = methodInvocation.getProxyApiAnnotation();

        // 获取MTuanHttpApi注解的appId，由于该appId是环境变量所以我们从environment中解析取出来
        String appIdVar = apiAnnotation.appId();
        appIdVar = environment.resolvePlaceholders(appIdVar);

        // 添加到查询参数中
        uniHttpRequest.putQueryParam("appId",appIdVar);

        /**
         *  生成签名sign字段
         */
        // 获取所有查询参数
        Map<String, Object> queryParam = uniHttpRequest.getHttpUrl().getQueryParam();

        // 获取请求体参数
        HttpBody body = uniHttpRequest.getBody();

        // 生成签名
        String signKey = createSignKey(queryParam,body);

        // 将签名添加到请求头中
        uniHttpRequest.putHeader("sign",signKey);

        return uniHttpRequest;
    }

    private String createSignKey(Map<String, Object> queryParam, HttpBody body) {
        // todo 伪代码
        // 1、将查询参数拼接成字符串
        String queryParamString = queryParam.entrySet()
                .stream().map(e -> e.getKey() + "="+e.getValue())
                .collect(Collectors.joining(";"));

        // 2、将请求体参数拼接成字符串
        String bodyString = "";
        if (body instanceof HttpBodyJSON){
            // application/json  类型的请求体
            bodyString = body.toStringBody();
        }else if (body instanceof HttpBodyFormData){
            // application/x-www-form-urlencoded 类型的请求体
            bodyString = body.toStringBody();
        }else if (body instanceof HttpBodyMultipart){
            // multipart/form-data 类型的请求体
            bodyString =  body.toStringBody();
        }

        // 使用公钥publicKey 加密拼接起来
        String sign = publicKey + queryParamString + bodyString;
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            byte[] digest = md.digest(sign.getBytes());
            return new String(digest);
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException(e);
        }
    }

    /**
     *  实现-postBeforeHttpMetadata： 发送Http请求时，可定义发送请求的行为 或者打印请求和响应日志。
     */
    @Override
    public UniHttpResponse postSendingHttpRequest(HttpSender httpSender, UniHttpRequest uniHttpRequest, HttpApiMethodInvocation<MTuanHttpApi> methodInvocation) {
        //  忽略 weatherApi.getToken的方法回调，否则该方法也会回调此方法会递归死循环。 或者该接口指定自定义的HttpApiProcessor重写postSendingHttpRequest
        Method getTokenMethod = ReflectionUtils.findMethod(WeatherServiceApi.class, "getToken",String.class,String.class);
        if (getTokenMethod == null || getTokenMethod.equals(methodInvocation.getMethod())){
            return httpSender.sendHttpRequest(uniHttpRequest);
        }

        // 1、动态获取token和sessionId.
        // 这个接口不应该回调这个方法,否则会递归死循环
        HttpResponse<String> httpResponse = weatherApi.getToken(appId, publicKey);

        // 从响应体获取令牌token
        String token = httpResponse.getBodyResult();
        // 从响应头中获取sessionId
        String sessionId = httpResponse.getHeader("sessionId");

        // 把这两个值放到此次的请求cookie中
        uniHttpRequest.addCookie(new Cookie("token",token));
        uniHttpRequest.addCookie(new Cookie("sessionId",sessionId));

        // 使用框架内置实现发送请求
        UniHttpResponse rsp = httpSender.sendHttpRequest(uniHttpRequest);

        log.info("开始发送Http请求 请求响应报文:{}",rsp.toHttpProtocol());

        return rsp;
    }

    /**
     *  实现-postAfterHttpResponseBodyResult： 反序列化后Http响应体的内容后回调，可对该结果进行二次处理返回
     * @param bodyResult                     Http响应体反序列化后的结果
     * @param rsp                            原始Http响应对象
     * @param methodInvocation               被代理的方法
     * @return
     */
    @Override
    public Object postAfterHttpResponseBodyResult(Object bodyResult, UniHttpResponse rsp, HttpApiMethodInvocation<MTuanHttpApi> methodInvocation) {
        if (bodyResult instanceof BaseRsp){
            BaseRsp baseRsp = (BaseRsp) bodyResult;
            // 设置
            baseRsp.setCode(999);
        }

        return bodyResult;
    }
}

```

上面我们分别重写了postBeforeHttpRequest、postSendHttpRequest、postAfterHttpResponseBodyResult三个生命周期的钩子方法去完成我们的需求，实现他们可以方便的发送一个Http请求的
过程中去织入我们的对接行为






