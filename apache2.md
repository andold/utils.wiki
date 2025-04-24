
# apache 2.4

```bash
sudo apt update
sudo apt upgrade
sudo apt install apache2
sudo htpasswd -c /etc/apache2/.htpasswd andold
sudo apt install libapache2-mod-jk
sudo a2enmod proxy
sudo a2enmod proxy_balancer
sudo a2enmod jk
sudo a2enmod lbmethod_bytraffic
sudo apachectl restart
sudo vi /etc/apache2/sites-available/000-default.conf
```

```vim
<VirtualHost *:80>
        ServerAdmin andold@naver.com
        #DocumentRoot /var/www/html

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        ProxyRequests off
        ProxyPreserveHost On

        <Location "/">
                Order deny,allow
                Allow from all
                Authtype Basic
                Authname "Password Required"
                AuthUserFile /etc/apache2/.htpasswd
                Require valid-user

                ProxyPass ajp://rpi.andold.kr:8009/ acquire=3000 timeout=600 Keepalive=On
        </Location>

        # no login root files
        <LocationMatch "^/((favicon.ico|robots.txt).*)">
                # no auth, no proxy
        </LocationMatch>

        # login required, all servers, load balancer ajp
        <Proxy "balancer://load_balancer_ajp">
                BalancerMember "ajp://opi5.andold.kr:8009" loadfactor=8 connectiontimeout=1 retry=604800
                BalancerMember "ajp://opi4.andold.kr:8009" loadfactor=8 connectiontimeout=1 retry=604800
                BalancerMember "ajp://opi0.andold.kr:8009" loadfactor=1 connectiontimeout=1 retry=604800
                BalancerMember "ajp://rpi.andold.kr:8009" loadfactor=1 connectiontimeout=1 retry=604800
                ProxySet failonstatus=404,405,500,503
                ProxySet lbmethod=bytraffic
                ProxySet stickysession=JSESSIONID
        </Proxy>

        # no login, all servers, load balancer ajp
        <LocationMatch "^/(?<context>(bhistory|stock).*)">
                ProxyPass "balancer://load_balancer_ajp/$1"
                ProxyPassReverse "http://andold.iptime.org/$1"
        </LocationMatch>

        # login service ajp
        <LocationMatch "^/(?<context>(bookmark|contact|exercise|household|ics).*)">
                Order deny,allow
                Allow from all
                Authtype Basic
                Authname "Password Required"
                AuthUserFile /etc/apache2/.htpasswd
                Require valid-user

                ProxyPass "balancer://load_balancer_ajp/$1"
                ProxyPassReverse "http://andold.iptime.org/$1"
        </LocationMatch>

</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
