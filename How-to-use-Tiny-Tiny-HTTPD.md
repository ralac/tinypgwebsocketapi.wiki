# Tiny Tiny HTTPD
## Build
```
:::bash
git clone https://github.com/mattn/tinytinyhttpd
cd tinytinyhttpd
./configure
make
sudo make install
```
## Run
```
/usr/local/sbin/tthttpd -p 8090 -d /srv/www/htdocs/ &
```