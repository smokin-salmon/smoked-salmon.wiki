To make viewing of certain information-heavy features easier, salmon offers a built-in web server that presents a visual view of spectrals and other data. This web server runs on localhost by default, and does not expose an interface to the rest of the internet. Because of this, there are certain extra steps which must be taken to view it on your local computer if you are running salmon on a remote server.

The web server is started automatically during the upload process when spectrals are ready for review, and stopped when you continue. It is not `salmon web`: that is the browser interface added in 0.16.0, on port 55155, with its own settings and login (see [Web Interface](https://github.com/smokin-salmon/smoked-salmon/wiki/Web-Interface)).

The host and port are configured under `[upload.web_interface]` in `config.toml`:

```toml
[upload.web_interface]
host = "127.0.0.1"
port = 55110
static_root_url = "/static"
```

The spectral viewer is accessible at `http://127.0.0.1:55110/spectrals` by default.

## Accessing over SSH

SSH conveniently lets you forward ports on your own computer to ports on a remote server. If you are SSHing into your remote server and wish to use the web server, you will need to modify your SSH command. Use the `-L` flag to forward the port. If your salmon web server is running on port `55110` on the remote host and you want to bind it to port `8080` locally, your SSH command should look like:

```bash
ssh -L 8080:127.0.0.1:55110 user@host
```

You will then be able to access the web server at `http://127.0.0.1:8080/spectrals` on your local machine while SSHed into the remote host.

## Setting up reverse proxies

SSH port forwarding should be enough for most people. However, if you wish to reverse-proxy salmon through another web server like Nginx or Apache, read the following.

### nginx (subdomain)

The configuration below redirects all HTTP traffic to HTTPS. Get your certificate from Let's Encrypt. The last two lines with the cert paths are commented out because `certbot --nginx -d salmon.$Domain` will handle that step for you.

Make sure your DNS is set up so that `salmon.$Domain` points to the right IP address. The following block should be saved as a file in `/etc/nginx/sites-available/` (e.g. named `salmon`), then symlinked to `sites-enabled`:

```bash
sudo ln -s /etc/nginx/sites-available/salmon /etc/nginx/sites-enabled/salmon
```

Check syntax with `sudo nginx -t` and reload with `sudo systemctl restart nginx`. Generate your SSL certificate with `certbot --nginx -d salmon.$Domain` and reload Nginx again for good measure.

```nginx
server {
    if ($host = salmon.$domain) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    listen [::]:80;
    server_name salmon.$domain;
    return 302 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name salmon.$domain;
    proxy_buffering off;

    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";
    add_header Referrer-Policy strict-origin;

    real_ip_header X-Forwarded-For;

    location / {
        proxy_pass http://localhost:55110;
        proxy_http_version 1.1;
        proxy_pass_header Authorization;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Connection "";
        proxy_buffering off;
        client_max_body_size 0;
        proxy_read_timeout 36000s;
        proxy_redirect off;
    }
#    ssl_certificate /path/to/fullchain.pem; # managed by Certbot
#    ssl_certificate_key /path/to/privkey.pem; # managed by Certbot
}
```

### nginx (location block)

If you already have a functioning web server configuration and don't want to set up a subdomain for salmon, you can proxy salmon via a location block on an existing domain. This allows it to be accessed from a `/salmon` path.

The following configuration options must be set in `config.toml`:

```toml
[upload.web_interface]
host = "127.0.0.1"
port = 55110
static_root_url = "/salmon/static"
```

Then append this location block to your existing nginx server block:

```nginx
location /salmon/ {
    proxy_pass http://127.0.0.1:55110/;
    error_log /var/log/nginx/error-salmon.log;
}
```

The salmon web interface will then be accessible at `https://yourdomain.tld/salmon/spectrals`.