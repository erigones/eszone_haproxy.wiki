#Installation

This page covers installation of a httpie client and an API service using uwsgi as a backend web server. API is written in a Python programming language. Used version of a Python is 2.7.9 and modules included contains django and djangorestframework. For futher list of a modules consult a [requirements file](https://github.com/erigones/eszone_haproxy/blob/master/requirements.txt).

##Install pip and virtualenv

If you do not have pip installed. Run following command based on your distribution first:

Ubuntu/Debian: <pre>apt-get install python-pip</pre>
Fedora/RHEL: <pre>yum install python-pip</pre>

After this, install python-virtualenv package to have a tool for creating separate virtual Python environments:

Ubuntu/Debian: <pre>apt-get install python-virtualenv</pre>
Fedora/RHEL: <pre>yum install python-virtualenv</pre>

##Install httpie

To install httpie, simply run following command, if pip is installed on your system:

<pre>pip install httpie</pre>

##Install API service

All following steps, present in this section, are required on a server, which will expose API service to a client. With a help from tools like python-pip and python-virtualenv, which installations are covered in a [previous section](https://github.com/erigones/eszone_haproxy/wiki/Installation#install-pip-and-virtualenv), installation covered in this section is distribution independent. 

1. Create directory, where will API application reside: <pre>mkdir -p /var/www/api-haproxy</pre>
2. Recursively clone the application into the created directory: <pre>git clone --recursive https://github.com/erigones/eszone_haproxy.git /var/www/api-haproxy</pre>
3. Create virtual environment: <pre>virtualenv -p python2.7 /var/www/api-haproxy/env</pre>
4. Source into the newly created virtual environment: <pre>source /var/www/api-haproxy/env/bin/activate</pre>
5. Install required Python modules: <pre>pip install -r /var/www/api-haproxy/requirements.txt</pre>

###Migrating database schema

Regardless of fact if you plan to use production or development environment, you should migrate a database after completing previous steps and changing values in a [settings file](https://github.com/erigones/api_haproxy/blob/master/settings.py) based on your taste. To migrate a database schema, simply run following command when sourced into virtualenv and you are located in an application root directory:

<pre>python manage.py migrate</pre>

###Development environment

After this step, if you have no intent to run application in a production environment, you are all done. To bring up a development server shipped with a Django, you can use following steps:

1. Change directory to where the application resides: <pre>cd /var/www/api-haproxy</pre>
2. Source into virtual environment: <pre>source env/bin/activate</pre>
3. Run development server: <pre>python manage.py runserver 0.0.0.0:8080</pre>

###Production environment

To run the application using a production ready server, you can follow next steps present in this section. These steps cover only simple deployment with uwsgi web server. To deploy more complex setups like an uwsgi web server in an emperor mode, consult documentation pages of server of your choice.

1. First, change directory to where the application resides: <pre>cd /var/www/api-haproxy</pre> 
2. Source into virtual environment: <pre>source env/bin/activate</pre>
3. Install uwsgi using pip: <pre>pip install uwsgi</pre>
Note: *If installation fails, you are probably missing python-dev package.*

4. Create simple configuration file called haproxy.ini with following content: <pre>
[uwsgi]
chdir=/var/www/api-haproxy
module=eszone_haproxy.wsgi:application
master=True
http=0.0.0.0:8080
pidfile=/tmp/api-haproxy-master.pid
max-requests=5000
daemonize=/var/log/uwsgi/api-haproxy.log
</pre>

5. Run server: <pre>uwsgi --ini haproxy.ini</pre>

After this, you are all done ! Do not forget to use some production ready database system and disable debug in a [settings file](https://github.com/erigones/api_haproxy/blob/master/settings.py). Proceed to next page, which describes how to operate with an API.