## Create the zone
```
triton instance create --name=shinyapps-001 --network=zones webproject z1-standard
ssh shinyapps-001
```
## Install Node 10 and create SSH key for github
```
npm i -g n
n 10
ssh-keygen
```
Copy the ssh public key and add it to `Deploy Keys` on Github (https://github.com/UQ-eLIPSE/shinyapps/settings/keys).

## Clone, build and setup Nginx to read the build distribution.
```
git clone git@github.com:UQ-eLIPSE/shinyapps.git
cd shinyapps
git checkout master
cd client
npm i
cp -R dist /var/www/htdocs
vim /etc/nginx/sites-enabled/https-site
   root         /var/www/htdocs/dist;
   location /ping {
                        access_log off;
                        return 200 'pong';
                }

nginx -t 
systemctl restart nginx
```
