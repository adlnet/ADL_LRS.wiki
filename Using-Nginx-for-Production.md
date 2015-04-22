### uWSGI
To setup uWSGI:

1. In your virtualenv: `pip install uwsgi==1.9.17.1`

2. Create a directory to keep your uWSGI .ini files (uWSGI Emperor refers to them as vassals). In this example we'll create it at ```/etc/uwsgi/vassals``` 

3. Here is an example uwsgi .ini file that you can copy and paste into a file (lets call it lrs_uwsgi.ini) in the ```/etc/uwsgi/vassals``` directory:

```shell
[uwsgi]

# Django-related settings
# the base directory of django project
chdir = /path/to/ADL_LRS
# Django's wsgi file
module = adl_lrs.wsgi:application
env = DJANGO_SETTINGS_MODULE = adl_lrs.settings
# virtualenv path
home = /path/to/virtualenv
enable-threads = true
workers = 5
processes = 5
harakiri = 10
vacuum = true
master = true
http-socket = :8000
daemonize = /path/to/lrs_uwsgi.log
```
NOTE: These are just example parameters you can set in the file. Include whatever parameters you need to for your system. A list of uWSGI config parameters can be found here [here](http://uwsgi-docs.readthedocs.org/en/latest/Options.html). Also, if you want to run multiple uWSGI instances, create a file for each one but make sure you change the http-socket parameter in each one and make sure they are all in the same directory. Your Nginx upstream section will have to also be adjusted to listen for each instance.

### Upstart

Create an Upstart script:
```
description     "lrs"

start on runlevel [2345]
stop on runlevel [!2345]

respawn

exec /path/to/virtualenv/bin/uwsgi --emperor /etc/uwsgi/vassals
```

If your server ever goes down, uWSGI will automatically start now and can be stopped and started:
```
sudo start lrs
sudo stop lrs
```

### Nginx
Once uWSGI is running, you'll want to install Nginx (make sure the user you're using is in the sudoers file for these steps):

`sudo apt-get install nginx` 

Open the Nginx configuration file located at `/etc/nginx/nginx.conf`

Make sure these two lines are in the http section:
```
include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
```

Save the file and open the default configuration file located at `/etc/nginx/conf.d/default.conf`  or `/etc/nginx/sites-enabled/default`

Here is what a basic configuration will look like:
```shell
#
# The default server
#
upstream lrs_server {
    server 127.0.0.1:8000 fail_timeout=0;
}
server {
    listen 80; #or whatever port you want to use
    server_name _;

    #full path to the project dir - the dir that contains the urls.py file
    root /path/to/ADL_LRS/adl_lrs;

    access_log /path/to/lrslogs/nginx_access.log;
    error_log /path/to/lrslogs/nginx_error.log;
    location / {
        try_files $uri @proxy_to_lrs;
        client_max_body_size 2M; #whatever limit you want to put on incoming request body sizes
    }

    location @proxy_to_lrs {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_pass http://lrs_server;
    }

    location /static/ {
        autoindex on;
        root /path/to/ADL_LRS/lrs;
    }
}
```

Restart Nginx `sudo service nginx restart`

Now you should be able to go to `http://localhost:<port>/xapi` and be able to view your LRS with full CSS that is being served by Nginx.

**NOTE:** This is a basic configuration. We highly recommend using https for security reasons. More on using SSL/https with Nginx can be found [here](http://nginx.org/en/docs/http/configuring_https_servers.html).
More in-depth installation instructions for it will be coming soon.