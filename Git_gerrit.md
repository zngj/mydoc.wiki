java -jar gerrit.war init -d /usr/local/gerrit


start gerrit:
/usr/local/gerrit/bin/gerrit.sh start

reindex:
java -jar gerrit.war reindex -d /usr/local/gerrit

check config:
cat /usr/local/gerrit/etc/gerrit.config
[gerrit]
    basePath = /opt/git
    canonicalWebUrl = http://10.45.130.212:9090/
[database]
    type = mysql
    hostname = 10.45.130.226
    database = reviewdb
    username = root
[index]
    type = LUCENE
[auth]
    type = LDAP
[ldap]
    server = ldap://tcledc01.cimc.com
    username = 00013236@cimc.com
    accountBase = DC=cimc,DC=com
    groupBase = DC=cimc,DC=com
[sendemail]
    smtpServer = email.cimc.com
    smtpUser = 0001312
[container]
    user = root
    javaHome = /usr/lib/jdk/jre
[sshd]
    listenAddress = *:29418
[httpd]
    listenUrl = http://*:9090/
[cache]
    directory = cache


Additional info:
Push tag:    refs/tags/*     Create Reference





#########git wiki
gollum
