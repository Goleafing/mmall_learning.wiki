Welcome to the mmall_learning wiki!
mmall商城架构演进

具体问题解决

问题1：

```
Caused by: java.io.FileNotFoundException: class path resource [datasource.properties] cannot be opened because it does not exist
```

原因：

在pom.xml文件里

```xml
<resources>

      <resource>
        <directory>src/main/resources.${deploy.type}</directory>
        <excludes>
          <exclude>*.jsp</exclude>
        </excludes>
      </resource>

      <resource>
        <directory>src/main/resources</directory>
      </resource>

</resources>
```

而在目录结构里设置为了

![1566269889752](C:\Users\JIANG\AppData\Roaming\Typora\typora-user-images\1566269889752.png)

在pom.xml文件里resources文件夹与resources.dev文件夹是平级关系，而在目录结构中resources.dev在resources文件夹之中，这样就会出现读取不到dataSource文件的情况。

解决办法：

将resources.dev文件夹放置为与resources文件夹平级的位置。



问题2：

idea中tomcat启动时控制台中文乱码

解决历程：

- 按照网上搜索结果修改了idea安装目录的bin下的idea64.exe.vmoptions，添加了

  ```properties
  -Dfile.encoding=UTF-8
  #下面这一行并没有操作
  -Dconsole.encoding=UTF-8
  ```

  没有效果，很是愤怒

- 修改idea真实的加载的配置文件，idea加载的配置文件不是在bin文件夹下面。真实加载的配置文件为C:\Users\JIANG\.IntelliJIdea2019.2\config\idea64.exe.vmoptions

  在里面添加配置为

  ```properties
  -Dfile.encoding=UTF-8
  ```

  效果很好哈哈哈！！！:smile::smile::smile: