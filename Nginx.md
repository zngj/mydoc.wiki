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




### a sample:
	worker_processes 4;
	error_log  /u01/nginx/logs/nginx_error.log  crit;
	pid        /u01/nginx/logs/nginx.pid;
	#Specifies the value for maximum file descriptors that can be opened by this process.
	worker_rlimit_nofile 51200;

	events {
        use epoll;
        multi_accept on;
        worker_connections 51200;
	}

	http {
        include       mime.types;
        default_type  application/octet-stream;
        log_format main '$http_x_forwarded_for $remote_addr [$time_local] $request '
                                 '$status $body_bytes_sent $request_time $upstream_response_time $http_referer $http_user_agent - - - - -';
        access_log  /u01/nginx/logs/access.log  main;
        error_log   /u01/nginx/logs/error.log;

        #charse  gb2312;

        server_names_hash_bucket_size 128;
        client_header_buffer_size 64k;
        large_client_header_buffers 6 4k;
        client_max_body_size 20m;
        server_tokens off;
        sendfile on;
        tcp_nopush     on;

        keepalive_timeout 180;


        tcp_nodelay on;

        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
        fastcgi_buffer_size 128k;
        fastcgi_buffers 256 4k;
        fastcgi_busy_buffers_size 256k;
        fastcgi_temp_file_write_size 256k;

        gzip on;
        gzip_min_length  1k;
        gzip_buffers    128 2k;
        gzip_http_version 1.0;
        gzip_comp_level 2;
        gzip_types       text/plain application/x-javascript text/css application/xml;
        gzip_vary on;
        gzip_proxied no_last_modified;

        #limit_zone  crawler  $binary_remote_addr  10m;
        upstream ces_interface_cluster {
            server 10.33.2.16:9090;
            server 10.33.2.105:8091;
            server 10.33.2.106:8092;
            server 10.33.2.71:8080;

        }
         upstream wechat{
                server 10.33.2.69:8081;
        }

        server {
                listen       7171;
                server_name  localhost;
                location /terminal_manager {
	#                 proxy_pass   http://10.33.2.16:9090/terminal_manager;
                      proxy_pass   http://10.33.2.105:9090/terminal_manager;
               }
               location /customer {
                    proxy_pass   http://10.33.2.69:8081/wechat;
              }
               location /wechat {
                        proxy_pass  http://wechat;
                        proxy_set_header        Host            $host;
                        proxy_set_header        X-Real-IP       $remote_addr;
                        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
                }

               location / {
                        proxy_pass http://ces_interface_cluster;
                        proxy_pass_header User-Agent;
                        proxy_set_header Host $host;
                        proxy_set_header X-Real-IP $http_x_forwarded_for;
                        proxy_set_header X-Forwarded-For $http_x_forwarded_for;
                }


               location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|flv|mp3|mp4|html)$ {
                        expires      30d;
               }

               location ~ .*\.(js|css)?$ {
                        expires      12h;
               }
               location = /stats {
                        stub_status     on;
                        access_log      off;
                      #  allow           10.111.113.101;
                       # deny            all;
               }



        }
         server {
            listen       443 ssl;
            ssl on;
            server_name  e-station.cimc.com;

            ssl_certificate      /u01/nginx/conf/e-station.pem;
            ssl_certificate_key  /u01/nginx/conf/e-station.key;

            ssl_session_cache    shared:SSL:1m;
            ssl_session_timeout  5m;

            ssl_ciphers  HIGH:!aNULL:!MD5;
            ssl_prefer_server_ciphers  on;
            location /terminal_manager {
                      proxy_pass   http://10.33.2.105:9090/terminal_manager;
               }
               location /customer {
                    proxy_pass   http://10.33.2.69:8081/wechat;
              }

               location / {
                        proxy_pass http://ces_interface_cluster;
                        proxy_pass_header User-Agent;
                        proxy_set_header Host $host;
                        proxy_set_header X-Real-IP $http_x_forwarded_for;
                        proxy_set_header X-Forwarded-For $http_x_forwarded_for;
                }

		}


	}
