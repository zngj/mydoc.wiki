Spring:
property-placeholder  不支持多个标签，spring只会读第一个

### Spring mybatis config
    <?xml version= "1.0" encoding ="UTF-8"?>
    <beans xmlns= "http://www.springframework.org/schema/beans"
        xmlns:p= "http://www.springframework.org/schema/p" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context"
        xmlns:mvc="http://www.springframework.org/schema/mvc" xmlns:osgi="http://www.springframework.org/schema/osgi"
        xmlns:aop="http://www.springframework.org/schema/aop" xmlns:tx="http://www.springframework.org/schema/tx"
        xmlns:task="http://www.springframework.org/schema/task"
        xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
              http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.0.xsd
              http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.0.xsd
              http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi-1.2.xsd
            http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.0.xsd
              http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.0.xsd
              http://www.springframework.org/schema/task 
              http://www.springframework.org/schema/task/spring-task-3.1.xsd
              " >
        <context:component-scan base-package="com.oocl" />

        <bean id= "dataSource"
               class= "org.springframework.jdbc.datasource.DriverManagerDataSource" >
               <property name= "driverClassName" value="oracle.jdbc.driver.OracleDriver" />
               <property name= "url"
                      value= "jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=hkir4qa1)(PORT=1521))(LOAD_BALANCE=off)(FAILOVER=on)(CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=ir4qa1.oocl)))" />
               <property name= "username" value ="user" />
               <property name= "password" value ="pwd" />
        </bean>



        <bean id= "sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean" >
               <property name= "dataSource" ref ="dataSource" />
               <property name= "configLocation" value ="classpath:mybatis-config.xml" />
        </bean>

        <bean class= "org.mybatis.spring.mapper.MapperScannerConfigurer" >
               <!-- mapping搜索的路径 -->
               <property name= "basePackage" value ="com.oocl.**.mapper" />
        </bean>

        <bean id= "sqlSession" class ="org.mybatis.spring.SqlSessionTemplate"
               scope= "prototype">
               <constructor-arg index= "0" ref ="sqlSessionFactory" />
        </bean>

    </beans>


### mybatis
	<?xml version= "1.0" encoding ="UTF-8" ?>
	 <!DOCTYPE configuration
	 PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
	 "http://mybatis.org/dtd/mybatis-3-config.dtd">
	<configuration>
        <settings>
               <setting name= "mapUnderscoreToCamelCase" value="true" />
               <!-- <setting name="cacheEnabled" value="true" />
              <setting name="lazyLoadingEnabled" value="true" />
              <setting name="multipleResultSetsEnabled" value="true" />
              <setting name="useColumnLabel" value="true" />
              <setting name="useGeneratedKeys" value="false" />
              <setting name="defaultExecutorType" value="SIMPLE" />
              <setting name="defaultStatementTimeout" value="100" />
              <setting name="safeRowBoundsEnabled" value="false" />
              <setting name="localCacheScope" value="SESSION" />
              <setting name="jdbcTypeForNull" value="OTHER" />
              <setting name="lazyLoadTriggerMethods" value="equals,clone,hashCode,toString" />
               -->
        </settings>
	</configuration>



### Spring atomikos configuration
	<?xml version= "1.0" encoding ="UTF-8"?>
	<beans xmlns= "http://www.springframework.org/schema/beans" xmlns:p="http://www.springframework.org/schema/p" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xmlns:context= "http://www.springframework.org/schema/context" xmlns:mvc="http://www.springframework.org/schema/mvc" xmlns:osgi="http://www.springframework.org/schema/osgi"
		xmlns:aop="http://www.springframework.org/schema/aop" xmlns:tx="http://www.springframework.org/schema/tx" xmlns:amq="http://activemq.apache.org/schema/core"
		xsi:schemaLocation= "http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
				  http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.1.xsd
				  http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-4.1.xsd
				  http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi-1.2.xsd
				http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-4.1.xsd
				  http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-4.1.xsd
			 http://activemq.apache.org/schema/core http://activemq.apache.org/schema/core/activemq-core.xsd">

		<context:property-placeholder location="classpath:activemq.properties" />
		<bean id="jmsConnectionFactory" class="org.apache.activemq.ActiveMQXAConnectionFactory" >
			<property name= "brokerURL" value ="${activemq.brokerURL}" />
		</bean >
		<bean id="atomikosConnectionFactory" class="com.atomikos.jms.AtomikosConnectionFactoryBean" init-method= "init" destroy-method="close" >
			<property name= "uniqueResourceName" value ="xaactivemq" />
			<property name= "xaConnectionFactory" ref ="jmsConnectionFactory" />
			<property name= "maxPoolSize" value ="40" />
		</bean >
		<bean id="userTransactionService" class="com.atomikos.icatch.config.UserTransactionServiceImp" init-method= "init" destroy-method="shutdownForce" >
			<constructor-arg>
				<props>
					<prop key="com.atomikos.icatch.service" >com.atomikos.icatch.standalone.UserTransactionServiceFactory </prop>
				</props>
			</constructor-arg>
		</bean >
		<bean id="atomikosTransactionManager" class="com.atomikos.icatch.jta.UserTransactionManager" depends-on=" dataSource,atomikosConnectionFactory,userTransactionService"
			init-method="init" destroy-method= "close">
			<property name= "forceShutdown" value ="false" />
		</bean >
		<bean id="atomikosUserTransaction" class="com.atomikos.icatch.jta.UserTransactionImp" depends-on="userTransactionService" >
			<property name= "transactionTimeout" value ="300" />
		</bean >
		<bean id="transactionManager" class="org.springframework.transaction.jta.JtaTransactionManager" depends-on="atomikosConnectionFactory" >
			<property name= "transactionManager" ref ="atomikosTransactionManager" />
			<property name= "userTransaction" ref ="atomikosUserTransaction" />
		</bean >
		<bean id="jmsTemplate" class= "org.springframework.jms.core.JmsTemplate" >
			<property name= "connectionFactory">
				<ref local= "atomikosConnectionFactory" />
			</property>
			<property name= "sessionTransacted" value="true" />
		</bean >
		<bean id= "dataSource" class ="com.atomikos.jdbc.AtomikosDataSourceBean" init-method="init" destroy-method= "close">
			<property name= "uniqueResourceName" value ="mysql/zjez" />
			<property name= "xaDataSourceClassName" value="com.mysql.jdbc.jdbc2.optional.MysqlXADataSource" />
			<property name= "xaProperties">
				<props>
					<prop key= "user">${jdbc.username} </prop>
					<prop key= "password">${jdbc.password} </prop>
					<prop key= "URL">${jdbc.url} </prop>
				</props>
			</property>
			<property name= "testQuery" value ="SELECT 1" />
		</bean>
	</beans>
