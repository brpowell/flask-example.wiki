## Setup

After you signup and login, you have to create a "droplet". Choose the options you want for the droplet and create it (the first option for size should be fine). When it's created, you will see an IP address next to the droplet name. This is the IP address that you will use to access the server from anywhere in the world. (the server and domain has been setup).

Note: you will receive an email from DO with the droplet name, IP address, username, and password.

Use ssh (or putty on windows) to login to your droplet on digital ocean.
```
$ ssh root@YOURIP
password:
new password:
```

You will be now in your droplet on DO. Update and install apache
```
$ sudo apt-get update
$ sudo apt-get install apache2
```

We need to install Web Server Gateway Interface (WSGI)
Open terminal and type the following command to install mod_wsgi:

`$ sudo apt-get install libapache2-mod-wsgi python-dev`

To enable mod_wsgi, run the following command:

`$ sudo a2enmod wsgi`

## Create/download a flask application

Use the following command to move to the /var/www directory:

`$ cd /var/www` 

Clone your project from git hub

```
$ git clone https://github.com/yourgithub/cs373-idb.git
$ cd cs373-idb
```
Setting up a virtual environment will keep the application and its dependencies isolated from the main system. Changes to it will not affect the cloud server's system configurations. In this step, we will create a virtual environment for our flask application.

We will use pip to install virtualenv and Flask. If pip is not installed, install it on Ubuntu through apt-get.

`$ sudo apt-get install python-pip`

If virtualenv is not installed, use pip to install it using following command:

`$ sudo pip install virtualenv`

Give the following command (where venv is the name you would like to give your temporary environment):

```
$ cd app 
$ sudo virtualenv -p python3 venv
```

Now activate the virtual environment with the following command:

`source venv/bin/activate`

If you have a requirements.txt file for your project, run

`(venv) $ pip install -r requirements.txt`

Otherwise you can install just Flask with this command:

`(venv) $ pip install Flask`

Next, run the following command to test if the installation is successful and the app is running:

`(venv) $ python app.py`

It should display "Running on http://localhost:5000/" or "Running on http://127.0.0.1:5000/". If you see this message, you have successfully configured the app.

The setup later will require your app folder to be a module. In Python the way to do this is to add a file called `__init__.py` to the folder, even if there is no content in it.

`touch /var/www/cs373-idb/app/__init__.py`

## Configure and Enable a New Virtual Host

Issue the following command in your terminal:

`$ sudo nano /etc/apache2/sites-available/cs373-idb`

NOTE: Newer versions of Ubuntu (13.10+) require a ".conf" extension for VirtualHost files -- run the following command instead:

`$ sudo nano /etc/apache2/sites-available/cs373-idb.conf`

Add the following lines of code to the file to configure the virtual host. **Be sure to change the ServerName to your domain or cloud server's IP address**:
```
<VirtualHost *:80>
		ServerName mywebsite.com
		ServerAdmin admin@mywebsite.com
		WSGIScriptAlias / /var/www/cs373-idb/app.wsgi
		<Directory /var/www/cs373-idb/app/>
			Order allow,deny
			Allow from all
		</Directory>
		Alias /static /var/www/cs373-idb/app/static
		<Directory /var/www/cs373-idb/app/static/>
			Order allow,deny
			Allow from all
		</Directory>
		ErrorLog ${APACHE_LOG_DIR}/error.log
		LogLevel warn
		CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Save and close the file. Enable the virtual host with the following command:

`$ sudo a2ensite cs373-idb`


## Create the .wsgi File

Apache uses the .wsgi file to serve the Flask app. Move to the /var/www/cs373-idb directory and create a file named app.wsgi with following commands:

```
$ cd /var/www/cs373-idb
$ sudo nano app.wsgi 
```

Add the following lines of code to the cs373-idb.wsgi file:

```
#!/usr/bin/python
import sys
import logging
logging.basicConfig(stream=sys.stderr)
sys.path.insert(0,"/var/www/cs373-idb/")

from app import app as application
application.secret_key = 'Add your secret key'
```

Now your directory structure should look like this:

```
|--------cs373-idb
|----------------app
|-----------------------static
|-----------------------templates
|-----------------------venv
|-----------------------__init__.py
|-----------------------app.py
|----------------app.wsgi
```

## Restart Apache

Restart Apache with the following command to apply the changes:

`sudo service apache2 restart`

You may see a message similar to the following:

_Could not reliably determine the VPS's fully qualified domain name, using 127.0.0.1 for ServerName_

This message is just a warning, and you will be able to access your virtual host without any further issues. To view your application, open your browser and navigate to the domain name or IP address that you entered in your virtual host configuration.

You have successfully deployed a flask application.
To check, go a web browser and type in your IP address


https://www.digitalocean.com/community/tutorials/how-to-deploy-a-flask-application-on-an-ubuntu-vps
https://www.youtube.com/watch?v=bMEAtCuFoiw
