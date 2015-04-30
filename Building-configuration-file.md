#Building configuration file

To start deploying some configuration files, we first need to build/create them. In this section, we will build simple HAProxy configuration file only to cover usage and explain functionality of each API call exposed to an user.

##Getting documentation - OPTIONS

Huge advantage of a Django framework is by default enabled **OPTIONS** HTTP method in each view, which will bring you up some useful information about its view. In the following preview is an example of such an information:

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

##Submitting configuration blocks - POST

Now its time to post some configuration blocks. Important part of eszone\_haproxy project is the api-haproxy submodule, which introduces main functionality. Its logic is to store information separated by sections representing real sections of a HAProxy configuration file to a database. Stored sections are stored in a serialized JSON representation and encoded to a Base64 format.

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=global configuration='{"daemon": "", "maxconn": 256}'</pre>

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=defaults configuration='{"mode": "http", "timeout connect": "5000ms", "timeout client": "50000ms", "timeout server": "50000ms"}'</pre>

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=frontend section_name=http-in configuration='{"bind": "*:80", "default_backend": "webservers"}'</pre>

<pre>http POST http://192.168.1.10:8080/v1/haproxy/section/ section=backend section_name=webservers configuration='{"option": "httpchk GET /health-check", "server s1": "backend01.example.org:8000 maxconn 32", "server s2": "backend02.example.org:8000 maxconn 32"}'</pre>

Do not forget, that parameters on a left side represents dictionary key values, thus they need to be unique. Also you should get answer to every **POST** request you made. Answer should start with *HTTP/1.1 201 CREATED* header and contain a checksum (unique identifier) of a newly created section. Whole answer looks like:

<pre>HTTP/1.1 201 CREATED
Allow: GET, POST, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "checksum": "cec19923e9a3df28f2730ae5e0ff3a79"
}
</pre>

##Listing only specific or all sections - GET

To get a list of all submitted sections, execute following command:
<pre>http GET http://192.168.1.10:8080/v1/haproxy/section/</pre>

To get details of a specific section, append its checksum to a request URL:
<pre>http GET http://192.168.1.10:8080/v1/haproxy/section/cec19923e9a3df28f2730ae5e0ff3a79/</pre>

##Using old configuration blocks - PUT

Every non-named section or a section with a unique name appears in a configuration file only once. If you replaced any configuration block with a newer version and wants to return to its previous version, you can simply 'touch' it, updating its modification time similalry to unix touch utility.

<pre>http PUT http://192.168.1.10:8080/v1/haproxy/section/cec19923e9a3df28f2730ae5e0ff3a79/</pre>

##Deleting configuration blocks - DELETE

If you simply want to delete an existing configuration section, run following command:

<pre>http DELETE http://192.168.1.10:8080/v1/haproxy/section/cec19923e9a3df28f2730ae5e0ff3a79/</pre>