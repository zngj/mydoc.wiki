### 一些命令
    cat /etc/hosts
    /etc/sysconfig/network
    chkconfig iptables off
    setenforce 0
    /usr/sbin/sestatus –v
    lsb_release -a
    rpm -qa|grep java
    vi /etc/profile
    yum -y install ntp
    chkconfig ntpd on
    ntpdate -u ntp.sjtu.edu.cn
    crontab -e
    netstat -tunlp
    cat wechat_access_log.2016-07-21.log |awk '{print $11}'|sort -n|uniq -c|sort -rn
    查ip : ip a
    查改DNS nameserver:  vi /etc/resolv.conf
    查路由: traceroute





JumpServer  跳板机

同步： rsync
线上压测：tcpcopy

开机启动：
vi /etc/rc.d/rc.local

查进程
ps -aux | grep tomcat

查进程环境变量
strings /proc/%pid%/environ


查端口
netstat –apn
看各状态连接
netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}' 


查进程监听的端口
netstat -anp|grep %pid%


网络诊断:
ping
traceroute
mtr:   把ping和traceroute并入一个程序的网络诊断工具
tcpdump  (tcpdump -i eth0 port 80 -s 2048 | grep 218.17.99.86)



重放：
tail -f  ext.log |grep ValidateC | awk -F "|" '{print $4}'|while read str ;do  curl -H "Content-type: application/json" -X POST   -d $str "http://open.myeslife.com:9001/parcel/validateChargePackage?appKey=AutoTest&sign=111" ; done
grep ValidateC ext.log|head -n 10| awk -F "|" '{print $4}'|while read str ;do  curl -H "Content-type: application/json" -X POST   -d $str "http://open.myeslife.com:9001/parcel/validateChargePackage?appKey=AutoTest&sign=111" ; done


tail -f  ext.log |grep FeedbackStart|grep BESTEXP | awk -F "|" '{print $4}'|while read str ;do  curl -H "Content-type: application/json" -X POST   -d $str "http://open.myeslife.com:9001/parcel/feedbackPackage?appKey=AutoTest&sign=111" ; done


查询IOwait:
vmstat
iostat -x 1
http://bencane.com/2012/08/06/troubleshooting-high-io-wait-in-linux/
