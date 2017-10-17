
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


    mysql -uroot -peBbTH9sY7.X9
     ALTER USER 'root'@'localhost' IDENTIFIED BY 'kDt5.dPwqdx-2qC';
     GRANT ALL PRIVILEGES ON *.* TO 'cgasdate'@'%' IDENTIFIED BY 'asdFud.3Adte!' WITH GRANT OPTION;

    vim /etc/my.cnf
       [mysqld]
       character_set_server=utf8
       init_connect='SET NAMES utf8'
    systemctl restart mysqld


## 