```
server {
    listen 44400;
    server_name 66.142.33.40;

    location / {
        proxy_pass http://10.0.18.65:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```