#Generating configuration file

After you are finished playing with blocks (configuration ones), it is time to move to a next step. Logical is to bring most currently posted configuration blocks into a template or a temporary file if you want and to have something to run validation and deployment processes against.

When template file is generated, only newest configuration blocks with a unique combination of section and section name are used. For example, if you posted a backend section called webservers yesterday and today posted its updated version, only today's version will be used in a final configuration file.

##Getting a documentation - OPTIONS

<pre>http OPTIONS http://192.168.1.10:8080/v1/haproxy/configuration/generate/</pre>
<pre>HTTP/1.1 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "description": "An API view handling generation process of a HAProxy configuration file. The generation process walks through all\nconfiguration sections stored in a database. Only newest one of each unique section type is retrieved from a\ndatabase and passed to a next step. Uniqueness of a section type is guaranteed by a combination of a section and\nsection name. The next step constructs a sorted list containing these selected objects, which represent specific\nconfiguration blocks, and based on an used request method either sends them in response or write them to a file.\nSections will be sorted as follows: global, defaults, defaults(named), frontend, backend, listen", 
    "name": "Ha Proxy Config Generate", 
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

##Getting preview of a configuration file - GET

It is useful to see which configuration blocks will be used in a generated template. To obtain such a list, use following API call:

<pre>http GET http://192.168.1.10:8080/v1/haproxy/configuration/generate/</pre>

##Generating configuration file - POST

If you decide to proceed, you need to generate configuration blocks into a regular file. To do this, it is enough to replace GET method in a previous API call with POST method:

<pre>http POST http://192.168.1.10:8080/v1/haproxy/configuration/generate/</pre>

After this, file specified by a directive HAPROXY_CONFIG_DEV_PATH will be created with newest configuration blocks. Mentioned directive can be found in a [settings file](https://github.com/erigones/api_haproxy/blob/master/settings.py) located at api_haproxy/settings.py, which resides in eszone\_haproxy project.