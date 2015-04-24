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