jstat -gcutil 15491 100 100   
jmap -histo:live 15491|head -n 20
 (comment: 15491-> pid)



JAVA_OPTS="$JAVA_OPTS -Xms1024m –Xmx2048m -XX:PermSize=256m -XX:MaxPermSize=256m -Xss512K -XX:+AggressiveOpts -XX:+UseBiasedLocking -XX:+UseConcMarkSweepGC  -XX:+CMSP
arallelRemarkEnabled -XX:CMSFullGCsBeforeCompaction=3  -XX:+UseCMSCompactAtFullCollection -XX:+UseFastAccessorMethods -Dsun.rmi.dgc.client.gcInterval=3600000 -Dsun.rmi.
dgc.server.gcInterval=3600000 -Dsun.lang.ClassLoader.allowArraySyntax=true -XX:+HeapDumpOnOutOfMemoryError  -XX:HeapDumpPath=/u01/apptmp"


看线程栈：
jstack %pid%
