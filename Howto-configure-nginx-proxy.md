On Ubuntu:

- Spegnere apache2

- `sudo apt install nginx`

- `sudo ufw allow 'Nginx HTTP'`

- `sudo mv /etc/nginx/conf.d/minikube.conf /etc/nginx`

- `systemctl status nginx`

- `systemctl restart nginx`

- `sudo unlink /etc/nginx/sites-enabled/default`

- `cd /etc/nginx/sites-available`

- `sudo nano reverse-proxy.conf`

```
server {
 listen 80;

 access_log /var/log/nginx/reverse-access.log;
 error_log /var/log/nginx/reverse-error.log;
location / {
 proxy_pass http://scoperunner.127.0.0.1.nip.io:8000/;
 proxy_set_header Host $host;
 proxy_set_header X-Real-IP $remote_addr;
 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 proxy_set_header X-Forwarded-Proto $scheme;
 }
}
```

- `sudo ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/reverse-proxy.conf`

- `sudo systemctl reload nginx`

- `systemctl restart nginx`