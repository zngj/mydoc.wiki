### 2015 年底入职改进

团队:
1. 编写入门指南，使新人能快速搭建环境
2. 安装配置nexus repo server, 将项目的repository指向team repository
3. 安装配置git daemon server ,指导团队向git转移
4. 协同引入ngnix并使用反向代理，将背后端口细节隐藏在运维层面，避免经常性错漏

功能:
1. 广告发布平台功能
2. 终端软件批量查询升级功能
3. 将终端下载软件/广告服务从主服务剥离出来
4. 添加包裹数据修改
5. 监测生产环境问题并跟踪处理

工程改进：
1.添加Transaction管理机制

    <bean id="transactionManager"
        class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource" />
    </bean>
    <tx:annotation-driven transaction-manager="transactionManager" />

2.引入spring profile，隔离环境配置
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd"

     <beans profile="production">
          <bean id="dataSource" class="org.springframework.jndi.JndiObjectFactoryBean">
               <property name="jndiName">
                    <value>java:comp/env/jdbc/zswgec</value>
               </property>
          </bean>
     </beans>
     <beans profile="test">
          <bean id="dataSource"
               class="org.springframework.jdbc.datasource.DriverManagerDataSource">
               <property name="driverClassName" value="com.mysql.jdbc.Driver" />
               <property name="url"
                    value="jdbc:mysql://10.45.130.223:3306/xxx?useUnicode=true&amp;characterEncoding=utf-8" />
               <property name="username" value="root" />
               <property name="password" value="root" />
          </bean>
     </beans>
3. 修改parent中resources的配置，启用src/main/resources, 避免手工复制打包
4. 引入activemq及相关机制
5. 配合redis集群升级
6. 引入aop切面对portal加密机制进行封装



### xxx