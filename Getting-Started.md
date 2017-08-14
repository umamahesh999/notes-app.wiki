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
# Download model from s3
$ sudo python download_model_From_s3.py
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

## Deploying code
### Tmux
> We use tmux to deploy our code. tmux is a software application that can be used to multiplex several virtual consoles, allowing a user to access multiple separate terminal sessions inside a single terminal window or remote terminal session.
```
# Create a tmux session for word server
$ tmux new -s word-server   # new session with name word-server will be created and attached
# run word server 
$ python wordserver.py
# Detach from the session using `cntrl + b` and `d`
# Create another tmux session for web server
$ tmux new -s web    # session named web will be created and attached
# Run the web server
$ cd web/  # change directory
$ uwsgi --http-socket :9090 --plugin python --wsgi-file wsgi.py --callable app
# Detach from the session using `cntrl + b` and `d`
# If you want to see the list of tmux sessions
$ tmux list-sessions
# To attach to existing sessions
$ tmux attach -t web/word-server 
```