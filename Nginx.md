### Setup
    yum install gcc-c++
    yum install -y pcre pcre-devel
    yum install -y zlib zlib-devel
    yum install -y openssl openssl-devel
    wget -c https://nginx.org/download/nginx-1.13.3.tar.gz
    tar -zxvf nginx-1.13.3.tar.gz

    ./configure
    make
    make install
    whereis nginx
    cd /usr/local/nginx/sbin/

    vim /etc/rc.local
    /usr/local/nginx/sbin/nginx





###自制https证书:
    openssl genrsa -des3 -out server.key 2048
    openssl req -new -key server.key -out server.csr
    cp server.key server.key.org
    openssl rsa -in server.key.org -out server.key
    openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

    nginx 配置:
    server {
        listen 80 default backlog=2048;
        listen       443;
        server_name  xxx.com;
        ssl on;
        ssl_certificate /data/cert/server.crt;
        ssl_certificate_key /data/cert/server.key;
        ssl_session_timeout 5m;
        ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers AESGCM:ALL:!DH:!EXPORT:!RC4:+HIGH:!MEDIUM:!LOW:!aNULL:!eNULL;
        ssl_prefer_server_ciphers   on;
     }
