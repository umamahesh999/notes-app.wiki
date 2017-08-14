## Installation 
Following this document should help you get a local word similarity tool running on your local machine.

### Install python 2.7, pip and vurtualenv on Ubuntu
```
sudo add-apt-repository ppa:fkrull/deadsnakes
sudo apt-get update
sudo apt-get install python2.7
sudo apt-get install python-pip python-dev build-essential
sudo pip install virtualenv
sudo pip install virtualenvwrapper
```

#### On Mac
```
brew install python
sudo easy_install pip
sudo pip install virtualenv
sudo pip install virtualenvwrapper
```

### Install Nginx
#### on Ubuntu
```
$ sudo apt-get install nginx
```
##### Notes
> * The part of the Nginx's config file we need resides in `/etc/nginx/sites-enabled/default`.
> * To edit the config file or run Nginx, you need to use `sudo`.

#### on Mac
```
$ brew install nginx
```
##### Notes
> * nginx's config file is in `/usr/local/etc/nginx/nginx.conf`.
> * To edit the config file or run nginx, you need to use sudo: `sudo nano /usr/local/etc/nginx/nginx.conf` and `sudo nginx ...`

## Setting up code
```
1. Pull the code from GitHub
$ git pull origin master
2. Install required python packages
# change directory to web
$ cd web/
$ sudo pip install -r requirements.txt
```

## Nginx configuration
```
# Edit nginx configuration
$ sudo vim /etc/nginx/nginx.conf
# add below configuration.

user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
        worker_connections 768;
        # multi_accept on;
}

http {
        server {
                listen 80;
                location / {
                        proxy_pass http://0.0.0.0:9090;
                }
        }
}

# Restart the nginx
$ sudo service nginx restart
```
