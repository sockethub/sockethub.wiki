## Using nginx as reverse proxy for Sockethub
Here's an example config for running Sockethub in production, using nginx as a reverse proxy server in front of it and Let's Encrypt for TLS:

```nginx
upstream _sockethub {
  server   localhost:10551;
}

map $http_upgrade $connection_upgrade {
  default upgrade;
  '' close;
}

server {
  listen 10550 ssl spdy;
  add_header Strict-Transport-Security "max-age=15768000";

  server_name sockethub.kosmos.org;

  access_log /var/log/nginx/sockethub.access.log json;
  error_log /var/log/nginx/sockethub.error.log warn;

  location / {
    proxy_pass http://_sockethub;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
   }

  ssl_certificate /etc/letsencrypt/live/sockethub.kosmos.org/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/sockethub.kosmos.org/privkey.pem;
}
```

## Using HAProxy as a reverse proxy for Sockethub

This is an example config which uses HAProxy as a reverse proxy to serve websocket connections to Sockethub, with TLS offloading. For clarity I cut out the other website config/proxying (which sends trafic to an nginx instance listening on a different localhost port for each website). This just has the websocket/sockethub specific routing configuration, along with the default settings (some of which may apply when using websockets). 

```haproxy
global
        log /dev/log    local0
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        stats socket /run/haproxy/admin.sock mode 660 level admin
        stats timeout 30s
        user haproxy
        group haproxy
        daemon

        maxconn 4096                  
        tune.ssl.default-dh-param 4096

        # Default SSL material locations
        ca-base /etc/ssl/certs
        crt-base /etc/ssl/private

        # Default ciphers to use on SSL-enabled listening sockets.
        # For more information, see ciphers(1SSL). This list is from:
        #  https://hynek.me/articles/hardening-your-web-servers-ssl-ciphers/
        ssl-default-bind-ciphers ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:ECDH+3DES:DH+3DES:RSA+AESGCM:RSA+AES:RSA+3DES:!aNULL:!MD5:!DSS
        ssl-default-bind-options no-sslv3

defaults
        log     global
        mode    http
        option  httplog
        option  dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
        errorfile 400 /etc/haproxy/errors/400.http
        errorfile 403 /etc/haproxy/errors/403.http
        errorfile 408 /etc/haproxy/errors/408.http
        errorfile 500 /etc/haproxy/errors/500.http
        errorfile 502 /etc/haproxy/errors/502.http
        errorfile 503 /etc/haproxy/errors/503.http
        errorfile 504 /etc/haproxy/errors/504.http

        option httpclose
        option redispatch

frontend public
    bind 0.0.0.0:80
    default_backend [default_website]

frontend public-ssl
    bind 0.0.0.0:443 ssl crt /etc/haproxy/fullchain_priv.pem ciphers ECDHE+aRSA+AES256+GCM+SHA384:ECDHE+aRSA+AES128+GCM+SHA256:ECDHE+aRSA+AES256+SHA384:ECDHE+aRSA+AES128+SHA256:ECDHE+aRSA+RC4+SHA:ECDHE+aRSA+AES256+SHA:ECDHE+aRSA+AES128+SHA:AES256+GCM+SHA384:AES128+GCM+SHA256:AES128+SHA256:AES256+SHA256:DHE+aRSA+AES128+SHA:RC4+SHA:HIGH:!aNULL:!eNULL:!LOW:!3DES:!MD5:!EXP:!PSK:!SRP:!DSS
    acl is_sockethub_path path_beg -i /sockethub
    use_backend sockethub if is_sockethub_path
    default_backend [default_website]

backend sockethub                                         
    timeout server 30s                                    
    option httpclose                                      
    option forwardfor                                     
    #reqrep ^([^\ ]*)\ /sockethub/(.*)     \1\ /\2        
    reqrep ^([^\ ]*)\ /sockethub(.*)     \1\ /sockethub\2 
    server wf1 127.0.0.1:10550  

...
```

