# spring源码编译

## 一、环境

```base
IDEA 2019
下载地址：自己找，自己破解
gradle 4.9
下载地址：https://services.gradle.org/distributions
spring5.x
下载地址：https://github.com/spring-projects/spring-framework
```

## 二、IDEA设置

![1586855039259](C:\Users\zhaoguangfu\AppData\Roaming\Typora\typora-user-images\1586855039259.png)

## 三、源码编译

### 方式一（idea中git拉取）

#### 1、选择spring5.x的git地址

#### 2、打开idea选择Get from Version Control，将地址复制到URL中，点击Clone(时间较长，耐心等待，如果网络不好，换个网络好的)

![1586854637236](C:\Users\zhaoguangfu\AppData\Roaming\Typora\typora-user-images\1586854637236.png)

#### 3、点击yes，等待build代码，直到出现以下提示。（耐心等待）

```base
CONFIGURE SUCCESSFUL in 1m 8s
CONFIGURE SUCCESSFUL in 790ms
```

#### 4、解决spring-core缺少两个jar

```base
1、下载spring-core.jar
2、通过jar cvf spring-cglib-repack.jar org\springframework抽取spring-cglib-repack.jar
3、通过jar cvf spring-objenesis-repack.jar org\springframework抽取spring-objenesis-repack.jar
4、在modules菜单下spring-core的Dependencies中关联这两个jar（双击点+然后选择jar点ok就可以）
```

![1586855275863](C:\Users\zhaoguangfu\AppData\Roaming\Typora\typora-user-images\1586855275863.png)

#### 5、创建model

![1586856363125](C:\Users\zhaoguangfu\AppData\Roaming\Typora\typora-user-images\1586856363125.png)

```base
1、new一个model，选择Gradle，勾选JAVA，点击next
2、输入model名称例如：spring-zgf
3、打开spring-zgf的
```

#### 6、测试

```base
1、在创建的model中找到build.gradle在dependencies里面增加compile(project(":spring-context"))
2、执行main方法测试
```

```java
@Configuration
@ComponentScan("com.test.zgf.service")
public class AppConfig {
}
```

```java
@Component
public class OrderServiceImpl {
}
```

```java
public class AnnotationConfigMainTest {

    public static void main(String[] args) {
        AnnotationConfigApplicationContext annotationConfigApplicationContext = new AnnotationConfigApplicationContext(AppConfig.class);
        OrderServiceImpl orderService = annotationConfigApplicationContext.getBean(OrderServiceImpl.class);
        System.out.println(orderService);
    }
}
```

### 方式二（下载代码）

