Use brew to install httpd (apache) and php
Cf.
https://medium.com/@romaninsh/install-php-7-2-on-macos-high-sierra-with-homebrew-bdc4d1b04ea6

Create virtual host  
In /etc/hosts add line  
127.0.0.1 <TAB> walltwisters  

In apaches' virtual host config: /usr/local/etc/httpd/extra/httpd-vhosts.conf  
  
`<VirtualHost *:8080>  `  
`    ServerAdmin webmaster@dummy-host.example.com  `  
`    DocumentRoot "/Users/toivo/NetBeansProjects/adams/draft/app/public"  `  
`    ServerName walltwisters  `  
`    ErrorLog "/usr/local/var/log/httpd/walltwisters-error_log"  `  
`    CustomLog "/usr/local/var/log/httpd/walltwisters-access_log" common  `  
`</VirtualHost>    `  


Directory access + url rewrite
Assure following two lines are uncommented:
LoadModule rewrite_module lib/httpd/modules/mod_rewrite.so
LoadModule php7_module /usr/local/opt/php/lib/httpd/modules/libphp7.so

Also add the following section:  
`<Directory "/Users/toivo/NetBeansProjects/adams/draft/app/public">`  
`  Require all granted`  
`  RewriteEngine On`  
`  RewriteBase "/"`  
`  RewriteCond %{REQUEST_FILENAME} !-d`  
`  RewriteCond %{REQUEST_FILENAME} !-f`  
`  RewriteRule "^(.+)$" "index.php?url=$1" [QSA,L]`  
` </Directory>`  

To make XDEBUG working:
Assure the following lines are read (in or via php.ini)
`[xdebug]`  
`zend_extension="/usr/local/opt/php72-xdebug/xdebug.so"`   
`[xdebug]`  
`xdebug.remote_enable = on`  
`xdebug.remote_handler=dbgp`  
`xdebug.remote_host=localhost`  
`xdebug.remote_port=9000`  
`xdebug.idekey="netbeans-xdebug"`  
`xdebug.remote_autostart=on`  
`xdebug.remote_log=/usr/local/var/log/xdebug.log`  

In Netbeans:  
Project Properties/Run Configuration  
Run As: Local Web Site (i.e. Apache)  
Project URL: http://walltwisters:8080/index.php  
Click 'Advanced':   
Debugger Proxy:  
Host: localhost  
Port: 9000  

Project Properties/Browser
Browser: Chrome with Netbeans Connector  

Cf. https://xdebug.org/docs/remote  
for XDEBUG documentation

