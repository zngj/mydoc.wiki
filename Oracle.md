ORA-12519, TNS:no appropriate service handler found
1. 运行 $ORALCE_HOME/bin/lsnrctl services  查看有没有services下的实例状态
一边默认oracle注册实例是动态
修改oracle注册实例为静态就可以解决了 


2. http://www.ezloo.com/2009/04/ora-12519_tnsno_appropriate_service_handler_found.html
有时候连得上数据库,有时候又连不上。
可能是数据库上当前的连接数目已经超过了它能够处理的最大值。

    select count(*) from v$process --当前的连接数
    select value from v$parameter where name = 'processes' --数据库允许的最大连接数

    修改最大连接数:
    alter system set processes = 300 scope = spfile;

    重启数据库:
    shutdown immediate;
    startup; 
