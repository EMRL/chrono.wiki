These are the steps to install Chrono on a minimal Centos 7 install, assuming you already have mysql/maria-db and networking setup.

## Database

Create a fresh database:

```
echo "CREATE DATABASE chrono DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci; 
GRANT ALL ON chrono.* TO 'chrono'@'localhost' IDENTIFIED BY 'chrono'; 
FLUSH PRIVILEGES;" | mysql -u root -p
```

Import the empty database schema:

> Change the value of `` `companies`.`subdomain` `` to match your subdomain if it is not `www`.
```
mysql -u chrono -p chrono < db/chrono.sql
```

Make sure to add/edit the local hostname, domain, and admin user in the companies table to reflect the name of your host.

## Install Ruby Version Manager (RVM)

[RVM](https://rvm.io/rvm/install) is a command-line tool which allows you to easily install, manage, and work with multiple ruby environments from interpreters to sets of gems. Super handy with all the outdated crap in this app.

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB;
curl -sSL https://get.rvm.io;
rvm install 1.8.7; 
rvm alias create default ruby-1.8.7
```

## Install Gems

Get your required gems installed - versions are very specific:

```
gem install rails -v 1.2.6; 
# Installs dependencies:
# activesupport-1.4.4 
# activerecord-1.15.6 
# actionpack-1.13.6 
# actionmailer-1.3.6 
# actionwebservice-1.2.6
gem install rake -v 0.8.7;
gem install mongrel -v 1.1.5; 
# Installs dependencies: 
# gem_plugin-0.2.3 
# daemons-1.2.4 
# fastthread-1.0.7 
# cgi_multipart_eof_fix-2.5.0
gem install ferret -v 0.11.6;
gem install fastercsv -v 1.5.0;
gem install tzinfo -v 0.3.16;
gem install eventmachine -v 0.12.10;
gem install json -v 1.2.0;
gem install json_pure -v 1.2.0; # Will ask to overwrite, that's ok
gem install RedCloth -v 4.2.2;
gem install icalendar -v 1.1.0;
gem install ZenTest -v 4.2.1;
gem install gchartrb -v 0.8;
gem install test-spec -v 0.10.0
gem install echoe -v 4.1;
gem install hoe -v 2.5.0; 
# Installs dependency 
# rubyforge-2.0.4
gem update --system 1.4.1
```

Then install ImageMagick:

```
yum install ImageMagick;
yum install ImageMagick-devel;
gem install rmagick -v 2.12.2;
# If gem fails to install, try version 1.15.13 instead
```
## Configuration
Configuration is setup in the following files:
```
config/database.yml-example
config/environment.rb-example
config/juggernaut-server.yml-example
config/ferret-server.yml-example
```
Edit them to reflect your local setup, and save copies of them removing the `-example` from the end of their file names.

## Launch the Server

To run Chrono:

```
sh ./chrono start
```

This basically runs three seperate ruby services that make up the app:

Mongrel - this is the primary app server, and runs on port 3000 by default.
Ferret - an information retrieval library. When importing our large database, it takes quite some time to generate it's full index.
Juggernaut - handles data being pushed to the client, giving real-time updates.
If you don't want to use the startup script, running these services directly from the command line can be done like so:

```
./script/ferret_server start
./script/server start &
./script/push_server
```

After you have launched the server, point a browser to http://hostname.yourdomain.com:3000 and see if it works.

## Proxy Setup

Having to go through port 3000 kinda sucks. You can configure Apache to to setup a proxy so it's not needed. Add the following code to `/etc/httpd/conf/httpd.conf`

```
<VirtualHost *:80>
	ServerName http://hostname.yourdomain.com
	ProxyRequests On
	<Proxy *>
		Order Allow,Deny
		Allow from all
	</Proxy>
	RewriteEngine On
	RewriteRule ^/(.*)$ http://hostname.yourdomain.com:3000/$1 [P,NC]
	ProxyPassReverse / http://hostname.yourdomain.com:3000/
</VirtualHost> 
```

Here's another option:

```
<VirtualHost *:80>
	ServerName hostname.yourdomain.com
	ProxyPreserveHost On
	ProxyPass / http://localhost:3000/
	ProxyPassReverse / http://localhost:3000/
</VirtualHost>
```

Here's what our server is currently using for port 80:

```
ServerName projects.emrl.com
ProxyRequests On
<Proxy *>
  Order Allow,Deny
  Allow from all
</Proxy>
RewriteEngine On

RewriteCond %{SERVER_NAME} =projects.emrl.com
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
ProxyPassReverse / https://projects.emrl.com:3000/
```

...and for port 443:

```
ServerName projects.emrl.com
ProxyRequests On
<Proxy *>
  Order Allow,Deny
  Allow from all
</Proxy>
RewriteEngine On
RewriteRule ^/(.*)$ http://projects.emrl.com:3000/$1 [P,NC]
ProxyPassReverse / http://projects.emrl.com:3000/
SSLCertificateFile /etc/letsencrypt/live/projects.emrl.com/cert.pem
SSLCertificateKeyFile /etc/letsencrypt/live/projects.emrl.com/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf
SSLCertificateChainFile /etc/letsencrypt/live/projects.emrl.com/chain.pem
```

If it throws a 503 error: 

To fix this, first test by setting the boolean dynamically (not permanent yet): 

```
setsebool httpd_can_network_connect 1 
```

If that works, you can set it so that the default policy is changed and this setting 
will persist across reboots: 

```
setsebool -P httpd_can_network_connect 1
```
 
## Email Integration

The setup consists of two steps; first setup a

an entry in `/etc/mail/virtusertable` to redirect all emails to your domain:

```
@hostname.yourdomain.com        chrono
```

This part goes in /etc/mail/aliases:

```
chrono: "|/path/to/chrono/script/runner -e production 'Mailman.receive(STDIN.read)'"
```

Make sure to `cd /etc/mail; make; make restart` after the changes are made.

If the above does not work, try the following.

Create file `/usr/local/bin/chrono_mail`

```
source $(/usr/local/rvm/bin/rvm 1.8.7 do /usr/local/rvm/bin/rvm env --path)
/path/to/chrono/script/runner -e production 'Mailman.receive(STDIN.read)'
```

Make it executable `chmod +x /usr/local/bin/chrono_mail`

Update alias to
```
chrono: "|/usr/local/bin/chrono_mail"
```