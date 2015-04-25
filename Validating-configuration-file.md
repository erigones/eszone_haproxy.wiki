#Validating configuration file

It is a very good practice, to validate freshly generated template before any deploying would take an effect. Validation expects HaProxy to be installed, it would not make sense to use API for HaProxy without HaProxy installed.

##Getting a documentation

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