In order to prevent **lighty** from close **CGI** connection after websocket upgrade, we need to build a patched version of **Lightttpd**.

Download source code for **lighttpd-1.4.49** and extract all files in a folder of your choice.
```
:::bash
cd path-do-folder
wget https://download.lighttpd.net/lighttpd/releases-1.4.x/lighttpd-1.4.49.tar.gz
tar -xvzf lighttpd-1.4.49.tar.gz
cd lighttpd-1.4.49
```

Now, we need to patch file `src/mod_cgi.c`.
```
:::diff
*** lighttpd-1.4.49.original/src/mod_cgi.c        2018-03-12 00:52:20.000000000 +0000
--- lighttpd-1.4.49.new/src/mod_cgi.c        2018-07-28 18:06:40.546179700 +0100
***************
*** 797,803 ****

                cgi_pid_add(p, hctx->pid, hctx);

!               if (0 == con->request.content_length) {
                        close(to_cgi_fds[1]);
                } else {
                        /* there is content to send */
--- 797,803 ----

                cgi_pid_add(p, hctx->pid, hctx);

!               if (0 == con->request.content_length && !hctx->conf.upgrade) {
                        close(to_cgi_fds[1]);
                } else {
                        /* there is content to send */

```
##### Build on Linux
```
:::bash
./configure --with-openssl
make
sudo make install
```
##### Build on Cygwin
```
:::bash
./configure --build=i686-pc-cygwin --with-openssl
make
make install
```