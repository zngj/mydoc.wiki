### 安装git server
login as root:
wget https://www.kernel.org/pub/software/scm/git/git-2.6.2.tar.gz
tar zxvf git-2.6.2.tar.gz
cd git-2.6.2
./configure
make
make install
whereis git
cd /opt/
mkdir /opt/git/
chgrp git git
chmod 774 git
groupadd git
useradd -g git git
passwd git       #(git1234)
vim /etc/event.d/local-git-daemon     #(with below content)
start on startup
stop on shutdown
exec /usr/local/bin/git daemon \
    --export-all --enable=upload-pack --enable=upload-archive --enable=receive-pack  \
    --user=git --group=git \
    --reuseaddr \
    --base-path=/opt/git 
respawn

login as git:
cd /opt/git
mkdir zjez.git
cd zjez.git
git init --bare

login as root:
/usr/local/bin/git daemon --export-all --enable=upload-pack --enable=upload-archive --enable=receive-pack --user=git --group=git --reuseaddr --base-path=/opt/git



### gerrit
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




git config remote.origin.push refs/heads/develop:refs/for/develop

#########git wiki
gollum



### 安装nexus repo server
tar zxvf nexus-2.11.4-01-bundle.tar.gz
mv nexus-2.11.4-01 /usr/local/nexus
export RUN_AS_USER=root
/usr/local/nexus/bin/nexus start

访问http://10.45.130.212:8081/nexus/   （默认用户名：admin      密码： admin123）


