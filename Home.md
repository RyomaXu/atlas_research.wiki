# 单机版搭建 #
官网下载:http://atlas.apache.org/Downloads.html
##1. 编译源码  ##

- 1)环境准备，jdk1.8以上，maven3.5(maven安装https://maven.apache.org/install.html)以上
- 2)编译前，修改pom.xml中一个jar包版本由3.0.1版本改为3.0.5版本，否则会报错
`<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>findbugs-maven-plugin</artifactId>
    <version>3.0.5</version>
</plugin> `
- 3)

		1. tar -zxf apache-atlas-1.0.0-sources.tar.gz   解压
		2. cd apache-atlas-sources-1.0.0/ 
		3. export MAVEN_OPTS="-Xms2g -Xmx2g"
		4. mvn clean validate -Denforcer.skip=true package -Pdist,embedded-hbase-solr(使用内嵌hbase solr)
		mvn clean validate -Denforcer.skip=true package -Pdist (不使用内嵌hbase solr，参考https://www.twblogs.net/a/5b80c8852b71772165a952e8/zh-cn)
- 4)打包完成后的jar包位于目录：\apache-atlas-sources-1.1.0\distro\target 中


##2.安装  ##
- 1)cp /root/apache-atlas/apache-atlas-sources-1.0.0/distro/target/apache-atlas-1.0.0-bin.tar.gz /opt/apache-atlas
- 2)cd /opt/apache-atlas && tar -zxvf apache-atlas-1.0.0-bin.tar.gz
- 3)cd bin 
- 4)python2.7 atlas_start.py 
- 5)校验apache-atlas是否启动成功： curl -u admin:admin http://localhost:21000/api/atlas/admin/version 
![](https://i.imgur.com/9UF1atM.png)
看到这个，恭喜你，启动成功了。
- 6)python2.7 quick_start.py管理界面登录入口 http://localhost:21000 用户名：admin 密码：admin 

##3.hive hook 部署  ##
修改atlas-application.properties
相关配置 配置文件位于：$ATLAS_HOME/conf/atlas-application.properties
添加如下配置：
    `
		######### Hive Hook Configs #######
		atlas.hook.hive.synchronous=false
		atlas.hook.hive.numRetries=3
		atlas.hook.hive.queueSize=10000
		atlas.cluster.name=primary
`
将apache atlas的安装目录拷贝到所有有hiveserver2的服务器中 
部署路径为：ATLAS_HOME=/opt/apache-atlas/apache-atlas-1.0.0

在cm中修改hiveserver2的配置 
![](https://i.imgur.com/nkWsFNZ.png)
![](https://i.imgur.com/5cCjkay.png)
![](https://i.imgur.com/ixnQWAc.png)
重启服务hiveserver2服务，完工。
##4.当中遇到的异常： ##
- ERROR:LifecyclePhaseNotFoundException
解决：
mvn install
mvn compiler:compile
mvn org.apache.maven.plugins:maven-compiler-plugin:compile
mvn org.apache.maven.plugins:maven-compiler-plugin:2.0.2:compile

- ERROR: No goals have been specified for this build. You must specify a valid lifecycle phase or a goal in the format <plugin-prefix>:<goal> or <plugin-group-id>:<plugin-artifact-id
解决：打开pom.xml 在build节点中 增加
<defaultGoal>compile</defaultGoal>


- ERROR: No sample data added to Apache Atlas Server
解决：要先python2.7  atlas_start.py 

##5.注意点： ##
- 版本jdk1.8,python2.7