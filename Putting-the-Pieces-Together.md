There are a few tools being used to run the LRS that some may not be familiar with. Some tools/steps are only used for when deploying a production-ready LRS while others are only for testing/development purposes. Here we'll try explaining everything the best we can and explain how everything works together.

### Development

The readme instructions cover pretty much everything to setup, but there are a few alternative commands to use while testing if you want to use Supervisor, Gunicorn, or use them together. Supervisor is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems and in this instance controls the web server. Gunicorn 'Green Unicorn' is a Python WSGI HTTP Server for UNIX.


###Supervisor

1. In your virtualenv: `pip install supervisor==3.0a12`

2. Create a supervisord.conf file in the ADL_LRS/ directory and past this in it:
```
[unix_http_server]
file=/tmp/supervisor.sock   ; (the path to the socket file)
;chmod=0700                 ; socket file mode (default 0700)
;chown=nobody:nogroup       ; socket file uid:gid owner
;username=user              ; (default is no username (open server))
;password=123               ; (default is no password (open server))

;[inet_http_server]         ; inet (TCP) server disabled by default
;port=127.0.0.1:9001        ; (ip_address:port specifier, *:port for all iface)
;username=user              ; (default is no username (open server))
;password=123               ; (default is no password (open server))

[supervisord]
logfile=/tmp/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
logfile_backups=10           ; (num of main logfile rotation backups;default 10)
loglevel=info                ; (log level;default info; others: debug,warn,trace)
pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
nodaemon=false               ; (start in foreground if true;default false)
minfds=1024                  ; (min. avail startup file descriptors;default 1024)
minprocs=200                 ; (min. avail process descriptors;default 200)

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket
;serverurl=http://127.0.0.1:9001 ; use an http:// url to specify an inet socket
;username=chris              ; should be same as http_username if set
;password=123                ; should be same as http_password if set
;prompt=mysupervisor         ; cmd line prompt (default "supervisor")
;history_file=~/.sc_history  ; use readline history if available

; The below sample program section shows all possible program subsection values,
; create one or more 'real' program: sections to be able to control them under
; supervisor.

[program:web]
command=python manage.py runserver --noreload           ; the program (relative uses PATH, can take args)
```
Run `supervisorctl` to check the status. You should see a task named web running. If you open a browser and visit http://localhost:8000/xapi you will hit the LRS.


###Gunicorn

1. In your virtualenv: `pip install gunicorn==0.14.2`

2. In settings.py under INSTALLED_APPS, add gunicorn to the list
 
3. `python manage.py run_gunicorn` - It starts the server on the local machine and by default runs on port 8000 on the IP address 127.0.0.1. You can pass in an IP Address and port number explicitly. This will NOT serve your static files.


###Supervisor with Gunicorn

1. In your virtualenv `pip install supervisor==3.0a12 gunicorn==0.14.2`

2. Create a supervisord.conf file in the ADL_LRS/ directory and past this in it:
```
[unix_http_server]
file=/tmp/supervisor.sock   ; (the path to the socket file)
;chmod=0700                 ; socket file mode (default 0700)
;chown=nobody:nogroup       ; socket file uid:gid owner
;username=user              ; (default is no username (open server))
;password=123               ; (default is no password (open server))

;[inet_http_server]         ; inet (TCP) server disabled by default
;port=127.0.0.1:9001        ; (ip_address:port specifier, *:port for all iface)
;username=user              ; (default is no username (open server))
;password=123               ; (default is no password (open server))

[supervisord]
logfile=/tmp/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
logfile_backups=10           ; (num of main logfile rotation backups;default 10)
loglevel=info                ; (log level;default info; others: debug,warn,trace)
pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
nodaemon=false               ; (start in foreground if true;default false)
minfds=1024                  ; (min. avail startup file descriptors;default 1024)
minprocs=200                 ; (min. avail process descriptors;default 200)

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket
;serverurl=http://127.0.0.1:9001 ; use an http:// url to specify an inet socket
;username=chris              ; should be same as http_username if set
;password=123                ; should be same as http_password if set
;prompt=mysupervisor         ; cmd line prompt (default "supervisor")
;history_file=~/.sc_history  ; use readline history if available

; The below sample program section shows all possible program subsection values,
; create one or more 'real' program: sections to be able to control them under
; supervisor.

[program:web]
command=gunicorn_django --bind 0.0.0.0:8000 --workers=2  adl_lrs/            ; the program (relative uses PATH, can take args)
```
You can check the status of the LRS the same way as before with Supervisor. This time no static files will be served since it is running on Gunicorn.
 

### Gunicorn vs uWSGI
As described above you use Gunicorn with Supervisor for testing purposes only. If you're looking to have more of a production environment, we recommend running uWSGI in Emperor mode and having Nginx listen for that.

### Production

Nginx is a high-performance HTTP server and reverse proxy, as well as an IMAP/POP3 proxy server that in this case will be used for serving our static files. For more information on using Nginx with Django and uWSGI, visit our Nginx [page](https://github.com/adlnet/ADL_LRS/wiki/Using-Nginx-for-Production).