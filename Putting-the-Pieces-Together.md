There are a few tools being used to run the LRS that some may not be familiar with. Some tools/steps are only used for when deploying a production-ready LRS while others are only for testing/development purposes. Here we'll try explaining everything the best we can and explain how everything works together.

### Development

The readme instructions cover pretty much everything to setup, but there are a few alternative commands to use while testing if you don't want to use Supervisor or if you want Django to serve the static files instead of setting up Nginx simply to test. Supervisor is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems and in this instance controls the web server.

#### Not using supervisor

If you don't feel like using Supervisor to control the Django web server, try these alternative commands:

`python manage.py runserver` - Starts a lightweight development web server on the local machine. By default, the server runs on port 8000 on the IP address 127.0.0.1. You can pass in an IP address and port number explicitly. This will serve your static files without setting up Nginx but must NOT be used for production purposes.

or

`python manage.py run_gunicorn` - Gunicorn 'Green Unicorn' is a Python WSGI HTTP Server for UNIX. This command is essentially what Supervisor runs. It starts the server on the local machine and by default runs on port 8000 on the IP address 127.0.0.1. You can pass in an IP Address and port number explicitly. This will NOT serve your static files.

### Gunicorn vs uWSGI
As described above we use Gunicorn with Supervisor for testing purposes only. If you're looking to have more of a production environment, we recommend running uWSGI in Emperor mode and having Nginx listen for that.

### Production

Nginx is a high-performance HTTP server and reverse proxy, as well as an IMAP/POP3 proxy server that in this case will be used for serving our static files. For more information on using Nginx with Django and uWSGI, visit our Nginx [page](https://github.com/adlnet/ADL_LRS/wiki/Using-Nginx-for-Production).