#Validating configuration file

It is a very good practice, to validate freshly generated template before any deploying would take an effect. Validation expects HAProxy to be installed, it would not make sense to use API for HAProxy without its previous installation.

##Getting documentation - OPTIONS

<pre>http OPTIONS http://192.168.1.10:8080/v1/haproxy/configuration/validate/</pre>
<pre>HTTP/1.1 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "description": "An API view interacting with 'haproxy' command utility to validate a previously generated HAProxy configuration\nfile. Validation process tries to load path to a file and command to be executed from a settings file. In the case,\nwhen there are no such settings available, the process uses hardcoded defaults. At the end of a process, an output\nfrom a validation is parsed and sent to a client.", 
    "name": "Ha Proxy Config Validation", 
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

##Validating - GET

This process is designed to validate template file generated in a [previous section](https://github.com/erigones/eszone_haproxy/wiki/Generating-configuration-file) by **POST** HTTP method. To complete successfully, API view is using path to a 'haproxy' binary and a generated configuration file, both defined by directives present in a [settings file](https://github.com/erigones/api_haproxy/blob/master/settings.py) located at api\_haproxy/settings.py. Directive HAPROXY_EXECUTABLE holds path to a binary, while HAPROXY_CONFIG_DEV_PATH directive stores path to a generated configuration file. 

Besides two early mentioned directives, validation process uses a specific command to validate configuration file with combination of them both.  Final representation of a HAPROXY_VALIDATION_CMD directive will then be:
<pre>HAPROXY_EXECUTABLE -f HAPROXY_CONFIG_DEV_PATH -c</pre>

Output of a validation API call represents parsed output of a HAProxy configuration test. I recommend to correct any errors or warnings before proceeding to deploying. Validation can by run by:

<pre> http GET http://192.168.1.10:8080/v1/haproxy/configuration/validate/</pre>