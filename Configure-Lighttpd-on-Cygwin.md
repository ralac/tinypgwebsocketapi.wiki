To use Lighttpd (lighty) on Cygwin to server web applications based on this project, we need to make some changes on configuration file.

To run **lighty** on Cygwin, modify `lighttpd.cong` as follows:
```
:::diff
*** path-do-folder/lighttpd-1.4.49/doc/config/lighttpd.conf    2018-03-12 00:52:20.000000000 +0000
--- /var/lib/lighttpd/lighttpd.conf     2018-07-29 09:30:06.092363800 +0100
***************
*** 85,96 ****
  ##  Basic Configuration
  ## ---------------------
  ##
! server.port = 80

  ##
  ## Use IPv6?
  ##
! server.use-ipv6 = "enable"

  ##
  ## bind to a specific IP
--- 85,96 ----
  ##  Basic Configuration
  ## ---------------------
  ##
! server.port = 8090

  ##
  ## Use IPv6?
  ##
! #server.use-ipv6 = "enable"

  ##
  ## bind to a specific IP
***************
*** 178,184 ****
  ##
  ## linux-sysepoll is recommended on kernel 2.6.
  ##
! server.event-handler = "linux-sysepoll"

  ##
  ## The basic network interface for all platforms at the syscalls read()
--- 178,184 ----
  ##
  ## linux-sysepoll is recommended on kernel 2.6.
  ##
! #server.event-handler = "linux-sysepoll"

  ##
  ## The basic network interface for all platforms at the syscalls read()
```

To enable **CGI**, modify `modules.conf` as follows:
```
:::diff
*** path-do-folder/lighttpd-1.4.49/doc/config/modules.conf     2018-03-12 00:52:20.000000000 +0000
--- /var/lib/lighttpd/modules.conf      2018-07-29 09:08:42.262075900 +0100
***************
*** 140,146 ****
  ##
  ## plain old CGI (mod_cgi)
  ##
! #include "conf.d/cgi.conf"

  ##
  #######################################################################
--- 140,146 ----
  ##
  ## plain old CGI (mod_cgi)
  ##
! include "conf.d/cgi.conf"

  ##
  #######################################################################
```

To enable **CGI** websocket upgrade and correct buffering, modify `cgi.conf` as follows:
```
:::diff
*** path-do-folder/lighttpd-1.4.49/doc/config/conf.d/cgi.conf  2018-03-12 00:52:20.000000000 +0000
--- /var/lib/lighttpd/conf.d/cgi.conf   2018-07-29 10:56:14.585175400 +0100
***************
*** 29,33 ****
--- 29,51 ----
  #   cgi.assign = ( "" => "" )
  #}

+ $HTTP["url"] =~ "\/app\/api\/.*\.log" {
+      url.access-deny = ("")
+ }
+
+ $HTTP["url"] =~ "\/app\/api\/tinypgwebapi.cgi" {
+     ##
+     ## Enable CGI upgrade
+     cgi.upgrade = "enable"
+
+     ##
+     ## Avoid buffer entire request body before connecting to backend
+     server.stream-request-body = 2
+
+     ##
+     ## Avoid buffer entire response body before sending to client
+     server.stream-response-body = 2
+ }
+
  ##
  #######################################################################
```
#### Running
```
:::bash
/usr/local/sbin/lighttpd -f /var/lib/lighttpd/lighttpd.conf
```