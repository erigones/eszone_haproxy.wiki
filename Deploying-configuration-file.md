#Deploying configuration file

Whenever you have decided, that generated configuration is fine to deploy, we need to actually deploy it. It is strongly recommended to run [validation](https://github.com/erigones/eszone_haproxy/wiki/Validating-configuration-file) API call first and correct any errors or warnings shown. 

##Getting documentation - OPTIONS
<pre>http OPTIONS http://192.168.1.10:8080/v1/haproxy/configuration/deploy/</pre>
<pre>HTTP/1.1 200 OK
Allow: POST, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "description": "An API view interacting with 'haproxy' command to deploy new configuration and reload a HAProxy daemon. This\nprocess tries to load commands as well as paths to configuration files from a settings.py file. In the case, when\nthere are no such settings available, the process uses hardcoded defaults. At the end, production configuration file\nis backed up and replaced with a development configuration file, followed by a restart or reload of a daemon.", 
    "name": "Ha Proxy Config Deploy", 
    "parses": [
        "application/json", 
        "application/x-www-form-urlencoded", 
        "multipart/form-data"
    ], 
    "renders": [
        "application/json", 
        "text/html"
    ]
}
</pre>

##Deploying configuration

When generated, and hopefully validated, template or configuration file is made, it is a good time to deploy it in a production. Of course, this will be nonsense if there is no HAProxy installed on your machine, so if there is non, simply install it using package manager shipped with your distribution.

API call to deploy configuration file, will be called as follows:
<pre>http POST http://192.168.1.10:8080/v1/haproxy/configuration/deploy/</pre>