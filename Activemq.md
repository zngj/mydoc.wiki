set ACTIVEMQ_DATA=D:\Dev\ActiveMQData
activemq.bat start


    DLQ configuration:
        <destinationPolicy>
            <policyMap>
              <policyEntries>
              <policyEntry queue=">">
                              <deadLetterStrategy>
                               <individualDeadLetterStrategy queuePrefix="" queueSuffix=".DLQ" useQueueForQueueMessages="true" />
                              </deadLetterStrategy>
                  </policyEntry>
                <policyEntry queue=">" expireMessagesPeriod="0" prioritizedMessages="false">
                </policyEntry>
              </policyEntries>
            </policyMap>
        </destinationPolicy>


    Authorization configuration:
        <plugins>
              <jaasAuthenticationPlugin configuration="activemq" />
             <authorizationPlugin>
             <map>
             <authorizationMap>
             <authorizationEntries>
             <authorizationEntry queue=">" read="admins" write="admins" admin="admins" />
              <authorizationEntry queue="ez.>" read="ezusers" write="ezusers" admin="ezusers" />
              <authorizationEntry topic="ez.>" read="ezusers" write="ezusers" admin="ezusers" />
              <authorizationEntry topic="ActiveMQ.Advisory.>" read="ezusers" write="ezusers" admin="ezusers"/>
             </authorizationEntries>
            </authorizationMap>
            </map>
            </authorizationPlugin>
       </plugins>


Camel configuration:
name space:     http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd

     <camelContext id="camel" xmlns="http://camel.apache.org/schema/spring"> 
       <route> 
           <description>Parcel routing ext</description> 
           <from uri="activemq:topic:parcel.update.tpc"/> 
           <to uri="activemq:queue:parcel.update.ext.que"/>  
       </route>
       <route> 
           <description>Parcel routing score</description> 
           <from uri="activemq:topic:parcel.update.tpc"/> 
           <to uri="activemq:queue:parcel.update.score.que"/> 
       </route> 
   </camelContext>


    <bean id="activemq" class="org.apache.activemq.camel.component.ActiveMQComponent" > 
       <property name="connectionFactory"> 
         <bean class="org.apache.activemq.ActiveMQConnectionFactory"> 
           <property name="brokerURL" value="vm://localhost?create=true"/>  
           <property name="userName" value="${activemq.username}"/> 
           <property name="password" value="${activemq.password}"/> 
         </bean> 
       </property> 
   </bean> 


    Mysql configuration:
        <persistenceAdapter>
                <!--  for mysql-ds below, add attribute: dataSource="#mysql-ds" -->
                 <jdbcPersistenceAdapter dataDirectory="${activemq.data}" dataSource="#mysql-ds" useDatabaseLock="true"
                 transactionIsolation="4"/>
        </persistenceAdapter>
    <bean id="mysql-ds" class="org.apache.commons.dbcp2.BasicDataSource" destroy-method="close">
             <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
             <property name="url" value="jdbc:mysql://10.33.1.123:3306/activemq?relaxAutoCommit=true"/>
             <property name="username" value="activemq"/>
             <property name="password" value="activemq"/>
             <property name="maxTotal" value="200"/>
             <property name="poolPreparedStatements" value="true"/>
    </bean>

