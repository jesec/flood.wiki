In order to use Flood behind a reverse proxy, you must be sure to forward all requests except static assets to Flood's node server.

## Served from a nested route

Often people want to expose multiple web applications with a single nginx config. This is possible using Flood's `baseURI` option and nginx's `proxy_pass`.

In the following configuration example, let's assume Flood is running at `127.0.0.1:3000`, and that you would like to serve Flood from nested route `/flood` (e.g. `https://some-domain.com/flood`).

Your nginx config should contain these rules:
```nginx
location /flood {
  proxy_pass http://127.0.0.1:3000/flood;
}
```

To serve static assets directly from nginx:
```nginx
location /flood/static {
  alias /path/to/flood/dist/assets/static;
}
```

Your Flood config should contain the following value:
```javascript
baseURI: '/flood/'
```

## Served from the root

Now, let's assume Flood is running at `127.0.0.1:3000`, and that you would like to serve Flood from the root (e.g. `https://some-domain.com`).

Your nginx config should contain these rules:
```nginx
location / {
  proxy_pass http://127.0.0.1:3000;
}
```

To serve static assets directly from nginx:
```nginx
location ~ \.(png|json|xml|ico|svg) {
  root /home/download/flood/dist/assets;
}

location /static {
  root /home/download/flood/dist/assets;
}

location /overview {
  default_type "text/html";
  alias /home/download/flood/dist/assets/index.html;
}

location /login {
  default_type "text/html";
  alias /home/download/flood/dist/assets/index.html;
}

location /register {
  default_type "text/html";
  alias /home/download/flood/dist/assets/index.html;
}
```

And your Flood config should contain the following values:
```javascript
baseURI: '/'
```

## Disable buffering

In both cases, in order to pass on the events from the event-stream, the request should not be buffered. You can disable buffering in nginx by adding these lines in your `location` block:

```nginx
proxy_set_header Connection '';
proxy_http_version 1.1;
chunked_transfer_encoding off;
proxy_buffering off;
proxy_cache off;
```

Note that these are only strictly required for the event stream, so if it poses problems you can set it only for the `/api/` location.

## HTTP Basic Auth

https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-http-basic-authentication

```
satisfy any;
allow 192.168.1.0/24; # Allows unauthenticated access from local network
deny all;

auth_basic "Private Server";
auth_basic_user_file /etc/nginx/.passwords.list;
```

To avoid double authentication, use ```disableUsersAndAuth``` option of Flood.

# ArchLinux - Install rTorrent, Flood and SFTP

https://rawsec.ml/en/archlinux-install-rtorrent-flood-sftp/