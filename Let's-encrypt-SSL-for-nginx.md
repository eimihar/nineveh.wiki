```
sudo yum install epel-release
sudo yum install certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com
```

##### original sources :
https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7

##### etc
https://certbot.eff.org/lets-encrypt/centosrhel7-nginx

### renew
```
certbot renew
```