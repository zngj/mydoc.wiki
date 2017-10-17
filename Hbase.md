

balance_switch true


mysql/mongodb/hbase同步到数据平台很容易，dbms有binlog，binlog通过kafka
connect（DBZ/Maxwell等）同步到Kafka，然后kafka stream对binlog进行转换（比如构造新记录，CDC）后写入另一个topic，kafka connect (hdfs appender,hbase updater)将CDC/binlog同步到HBase/HDFS。原来所有直接访问原来数据源的应用改为访问数据平台
