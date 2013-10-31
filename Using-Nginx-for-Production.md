### uWSGI
To setup uWSGI:
1. Move the lrs1_uwsgi.ini, lrs2_uwsgi.ini, and lrs3_uwsgi.ini files to /etc/uwsgi/vassals
2. Create and Upstart script:
```
description     "lrs"

start on runlevel [2345]
stop on runlevel [!2345]

respawn

exec /path/to/virtualenv/bin/uwsgi --emperor /etc/uwsgi/vassals
```

3. If your server ever goes down, uWSGI will automatically start now and can be stopped and started:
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

Save the file and open the default configuration file located at `/etc/nginx/conf.d/default.conf`

Here is what a basic configuration will look like:
```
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