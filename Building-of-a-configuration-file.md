#Building of a configuration file

To start deploying some configuration files, we first need to build/create them. In this section, we will build simple HaProxy configuration file only to cover usage and explain functionality of each API call exposed to an user.

##Getting documentation

Huge advantage of a Django framework is by default enabled **OPTION** HTTP method in each view, which will bring you up some useful information about its view. In the following preview is an example of such an information:

<pre>http OPTIONS http://192.168.1.10:8080/v1/haproxy/section/</pre>
<pre>HTTP/1.1 200 OK
Allow: GET, POST, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "description": "An API view handling build process of a HAProxy configuration file. Specific configuration directives are posted in\nsections, which are then formatted and stored in a database. Posted sections are versioned with a md5 checksum and\ncreate time, thus most currently posted section is always used in a final configuration. In a need to use a specific\nolder section, method implementing PUT provides similar functionality to an unix touch command, moving touched\nsection to top of a selection process.", 
    "name": "Ha Proxy Config Build", 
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

##Submitting configuration blocks

Now its time to post some configuration blocks. Important part of eszone\_haproxy project is the api-haproxy submodule, which introduces main functionality. Its logic is to store information separated by sections representing real sections of a HaProxy configuration file to a database. Stored sections are stored in a serialized JSON representation and encoded to a Base64 format.

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=global configuration='{"daemon": "", "maxconn": 256}'</pre>

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=defaults configuration='{"mode": "http", "timeout": "connect 5000ms", "timeout": "client 50000ms", "timeout": "server 50000ms"}'</pre>

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=frontend section_name=http-in configuration='{"bind": "*:80", "default_backend": "webservers"}'</pre>

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=backend section_name=webservers configuration='{"option": "httpchk GET /health-check", "server": "s1 backend01.example.org:8000 maxconn 32", "server": "s2 backend02.example.org:8000 maxconn 32"}'</pre>

You should get answer to every **POST** request you made. Answer should starts with *HTTP/1.1 201 CREATED* header and contain a checksum (unique identifier) of a newly created section. Whole answer looks like:

<pre>HTTP/1.1 201 CREATED
Allow: GET, POST, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "checksum": "cec19923e9a3df28f2730ae5e0ff3a79"
}
</pre>