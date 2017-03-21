# Using nginx as reverse proxy for Sockethub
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