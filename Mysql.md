
### Setup:

    wget http://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
    yum localinstall mysql57-community-release-el7-11.noarch.rpm
    yum repolist enabled | grep "mysql.*-community.*"
    yum install mysql-community-server
    systemctl start mysqld
    systemctl status mysqld
    systemctl enable mysqld
    systemctl daemon-reload
    cat /var/log/mysqld.log|grep temporar




### DB
create user 'amdb'@'%' identified by 'amdb';
grant all on amdb.* to 'amdb'@'%'  identified by 'amdb'  with grant option;
CREATE DATABASE `amdb` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


    mysql -uroot -peBbTH9sY7.X9
     ALTER USER 'root'@'localhost' IDENTIFIED BY 'kDt5.dPwqdx-2qC';
     GRANT ALL PRIVILEGES ON *.* TO 'cgasdate'@'%' IDENTIFIED BY 'asdFud.3Adte!' WITH GRANT OPTION;

    vim /etc/my.cnf
       [mysqld]
       character_set_server=utf8
       init_connect='SET NAMES utf8'
    systemctl restart mysqld


## 锁相关
查看活动进程
select * from information_schema.PROCESSLIST where info is not null

杀掉某查询
kill %queryId%


查找锁
SELECT tab.*,tab1.`HOST` FROM
(SELECT DISTINCT b.trx_id blocking_trx_id,
                     CONCAT ('kill ',b.trx_mysql_thread_id,';') thread_id,
                     SUBSTRING(p.HOST, 1, INSTR(p.HOST, ':') - 1) blocking_host,
                     SUBSTRING(p.HOST, INSTR(p.HOST, ':') + 1) blocking_port,
                     IF(p.COMMAND = 'Sleep', p.TIME, 0) idel_in_trx,
                     b.trx_query blocking_query,
                     r.trx_id waiting_trx_id,
                     r.trx_mysql_thread_id waiting_thread,
                     TIMESTAMPDIFF(SECOND, r.trx_wait_started, CURRENT_TIMESTAMP) wait_time,
                     r.trx_query waiting_query,
                     l.lock_table waiting_table_lock
       FROM information_schema.INNODB_LOCKS l
       LEFT JOIN information_schema.INNODB_LOCK_WAITS w
         ON w.requested_lock_id = l.lock_id
       LEFT JOIN information_schema.INNODB_TRX b
         ON b.trx_id = w.blocking_trx_id
       LEFT JOIN information_schema.INNODB_TRX r
         ON r.trx_id = w.requesting_trx_id
       LEFT JOIN information_schema.PROCESSLIST p
         ON p.ID = b.trx_mysql_thread_id
     ORDER BY wait_time DESC) tab ,PROCESSLIST tab1
     WHERE tab.waiting_thread = tab1.id;
    

 SELECT DISTINCT b.trx_id blocking_trx_id,
                     CONCAT('kill ',b.trx_mysql_thread_id,';') ,
                     SUBSTRING(p.HOST, 1, INSTR(p. HOST, ':') - 1) blocking_host,
                     SUBSTRING(p.HOST, INSTR(p. HOST, ':') + 1) blocking_port,
                     IF(p.COMMAND = 'Sleep', p.TIME, 0) idel_in_trx,
                     b.trx_query blocking_query,
                     r.trx_id waiting_trx_id,
                     r.trx_mysql_thread_id waiting_thread,
                     TIMESTAMPDIFF(SECOND, r.trx_wait_started, CURRENT_TIMESTAMP) wait_time,
                     r.trx_query waiting_query,
                     l.lock_table waiting_table_lock
       FROM information_schema.INNODB_LOCKS l
       LEFT JOIN information_schema.INNODB_LOCK_WAITS w
         ON w.requested_lock_id = l.lock_id
       LEFT JOIN information_schema.INNODB_TRX b
         ON b.trx_id = w.blocking_trx_id
       LEFT JOIN information_schema.INNODB_TRX r
         ON r.trx_id = w.requesting_trx_id
       LEFT JOIN information_schema.PROCESSLIST p
         ON p.ID = b.trx_mysql_thread_id
     ORDER BY wait_time DESC;


查行锁
     SELECT distinct b.trx_id blocking_trx_id,
                     concat('kill ',b.trx_mysql_thread_id,';') 源头锁thread_id,
                     SUBSTRING(p.HOST, 1, INSTR(p.HOST, ':') - 1) blocking_host,
                     SUBSTRING(p.HOST, INSTR(p.HOST, ':') + 1) blocking_port,
                     IF(p.COMMAND = 'Sleep', p.TIME, 0) idel_in_trx,
                     b.trx_query blocking_query,
                     r.trx_id waiting_trx_id,
                     r.trx_mysql_thread_id waiting_thread,
                     TIMESTAMPDIFF(SECOND, r.trx_wait_started, CURRENT_TIMESTAMP) wait_time,
                     r.trx_query waiting_query,
                     l.lock_table waiting_table_lock
       FROM information_schema.INNODB_LOCKS l
       LEFT JOIN information_schema.INNODB_LOCK_WAITS w
         ON w.requested_lock_id = l.lock_id
       LEFT JOIN information_schema.INNODB_TRX b
         ON b.trx_id = w.blocking_trx_id
       LEFT JOIN information_schema.INNODB_TRX r
         ON r.trx_id = w.requesting_trx_id
       LEFT JOIN information_schema.PROCESSLIST p
         ON p.ID = b.trx_mysql_thread_id
     ORDER BY wait_time DESC;
