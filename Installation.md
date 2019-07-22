Prerequisites
============
- Linux or other *Nix Like operating system i.e. [Debain 9](https://www.debian.org/distrib/netinst)
- A valid domain name (you can perchase one from [Namecheap](https://www.debian.org/distrib/netinst) or any other reseller)
- [Nginx (version `1.10.0+`)](https://nginx.org/en/download.html)
  - **Optional:** if you want to use SSL/HTTPS [certbot](https://certbot.eff.org/lets-encrypt/debianstretch-nginx)
- [MongoDB (version `4.0+`)](https://www.mongodb.com/download-center/community)
- [NodeJS (version `10+`)](https://nodejs.org/en/download/)

Installation
============
0. Make sure you are in your HOME directory: `cd ~`
1. Clone the repository: `git clone https://github.com/cmd430/stash.red.git`  
2. Change into the stash.red directory: `cd stash.red`
3. Install dependencies: `npm install --only=prod`
4. Edit the port from `80` to any other free port in `config.js` 
  *A good port to use is port `3000`  
  *you can use `sed -i 's/port: 80/port: 3000/g' config.js`  
  ***Optional:** Edit any other settings in `config.js` to suit your needs
5. Change into Nginx sites-available: `cd /etc/nginx/sites-available`
6. Create the following new files
   1. `stash.red`
   2. `image.stash.red`
   3. `video.stash.red`
   4. `audio.stash.red`
   5. `download.stash.red`
   6. `cors.stash.red`
7. Put the following into them  
  *make sure to substitute the correct port number and domain

> stash.red
```nginx
server {
  server_name your_domain.tld;
  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
    proxy_request_buffering off;
  }
  client_max_body_size 500M;
}
```
> image.stash.red
```nginx
server {
  server_name image.your_domain.tld;
  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```
> video.stash.red
```nginx
server {
  server_name video.your_domain.tld;
  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```
> audio.stash.red
```nginx
server {
  server_name audio.your_domain.tld;
  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```
> download.stash.red
```nginx
server {
  server_name download.your_domain.tld;
  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```
> cors.stash.red
```nginx
server {
  server_name cors.your_domain.tld;
  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```
7. Create Symlinks for the sites to enable them in Nginx
```bash
cd ../sites-enabled
sudo ln -s ../sites-available/stash.red .
sudo ln -s ../sites-available/image.stash.red .
sudo ln -s ../sites-available/video.stash.red .
sudo ln -s ../sites-available/audio.stash.red .
sudo ln -s ../sites-available/download.stash.red .
sudo ln -s ../sites-available/cors.stash.red .
sudo rm default
```
8. Run `sudo nginx -t` to make sure the configs are valid

**Optional SSL/HTTPS** run certbot to generate ssl certificates `sudo certbot --nginx`  
   *when it asks if you'd like to automatically redirect HTTP traffic to HTTPS traffic make sure to select this option

9. If Nginx is running Reload Nginx: `sudo nginx -s reload` or you can use `sudo service nginx start` if it is not running
10. If everything is correct you can now change back to the stash.red install: `cd ~/stash.red`
11. you can now start the server with `npm run server`