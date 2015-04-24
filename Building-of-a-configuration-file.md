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
