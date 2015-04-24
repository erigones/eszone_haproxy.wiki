#Installation

This page covers installation of a httpie client and an API service using uwsgi as a backend web server. API is written in a Python programming language. Used version of a Python is 2.7.9 and modules included contains django and djangorestframework. For futher list of a modules consult a [requirements file](https://github.com/erigones/eszone_haproxy/blob/master/requirements.txt).

##Install httpie

To install httpie, simply run following command, if pip is installed on your system:

<pre>pip install httpie</pre>

If you do not have pip installed. Run following command based on your distribution first:

Ubuntu/Debian: <pre>apt-get install python-pip</pre>
Fedora/RHEL: <pre>yum install python-pip</pre>

##Install API service

All following steps, present in this section, are required on a server, which will expose API service to a client. With a help from a python-pip package, which installation is covered in a [previous section](https://github.com/erigones/eszone_haproxy/wiki/Installation#install-httpie), is installation covered in this section distribution independent. 