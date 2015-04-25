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

##Deploying configuration - POST

When generated, and hopefully validated, template or configuration file is made, it is a good time to deploy it in a production. Of course, this will be nonsense if there is no HAProxy installed on your machine, so if there is non, simply install it using package manager shipped with your distribution.

API call to deploy configuration file, will be called as follows:

<pre>http POST http://192.168.1.10:8080/v1/haproxy/configuration/deploy/</pre>

This process checks existence of a template file first. Path to this file is provided within a directive HAPROXY_CONFIG_DEV_PATH. If it succeeds, process then moves to an existence check of a currently deployed production configuration. Path to this configuration is stored inside a directive called HAPROXY_CONFIG_PATH, which by default assumes that configuration is at /etc/haproxy/haproxy.cfg.

When both, development and production, files exists, process first renames production configuration file (HAPROXY_CONFIG_PATH), appending '.bak' extension at the end of a name. Then, development configuration file (HAPROXY_CONFIG_DEV_PATH) is moved to take a place of a production file, for example as a /etc/haproxy/haproxy.cfg.

After swap of files has been done, there is last step to take. We need to reload HAProxy, so it can runs with a new configuration. Assuming that bash shell is present on your machine, process tries to reload HAProxy online, storing pids of a child processes into a temporary file, so they can be loaded back after reload. Command used to accomplish this is as following:

<pre>BASH_PATH HAPROXY_EXECUTABLE -f HAPROXY_CONFIG_PATH -p /var/run/haproxy-pids.pid -sf <code>$(&lt;/var/run/haproxy-pids.pid)</code></pre>

If there is no bash present, reload process defaults to a restart of HAProxy with command defined in a directive HAPROXY_RESTART_CMD. All directives can be modified in a [settings file](https://github.com/erigones/api_haproxy/blob/master/settings.py).