#Authentication

##Introduction

Authentication is not forgotten in this project, although there is expectation that you will expose this API service only to specific machines or hide it behind NAT and firewalls in a private network. If you need to, api\_core sub module presents simple token authentication, which requires user to pass uuid token in a request body to successfully validate and execute API call.

Currently, authentication from the api\_core sub module is not integrated into api\_haproxy sub module at all. So, if you want to authenticate every request made against HAProxy processes, you need to slightly modify source code. This modification is covered below:

1. Import permissions and authentication modules by adding following lines to the top of a api\_haproxy/views.py file:

```python
from rest_framework.permissions import IsAuthenticated
from api_core.authentication import SimpleTokenAuthentication
```

2. Add permissions and authentication classes as attributes to each APIView you want to authenticate. For example:

```python
class TestAuthView(APIView):
    authentication_classes = (SimpleTokenAuthentication, )
    permission_classes = (IsAuthenticated, )
```

##Authenticating

From now on, you can make HTTP requests with an authentication.token field in them, assuming you have created first token by a hand. Example request would be:

<pre>http GET http://192.168.1.10:8080/v1/authentication-token/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>

If you do not have any token created yet, you can simply generate it by an included tool called 'generate_token.py'. To generate token, source into virtual environment and then run:
<pre>python generate_token.py</pre>

##Managing tokens - GET/POST/PUT/DELETE

We will use previously generated string 'e4f328ef-a5ec-4964-9141-65839f380c29' as our example token. You should generate your own token first as described in [early section](https://github.com/erigones/eszone_haproxy/wiki/Authentication#Authenticating) before proceeding. 

###Retrieving tokens

To get a list of all tokens or only information about specific token, you should make request using **GET** method against URL <a>http://192.168.1.10:8080/v1/authentication-token/</a>. If you need specific token, simply append its id to a requested URL. Whole API calls would be as follows:

List of all tokens:
<pre>http GET http://192.168.1.10:8080/v1/authentication-token/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>

Preview of a specific token:
<pre>http GET http://192.168.1.10:8080/v1/authentication-token/1/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>

###Creating tokens

Creation of a new token is handled by a method responding to **POST** request. Output of this call presents same information about newly created token as when listed with GET method. To create new token, execute following command:

<pre>http POST http://192.168.1.10:8080/v1/authentication-token/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>

###Updating tokens

Created tokens can be disabled or enabled with a help from **PUT** request. Every new token is enabled by default. If you have some reason to disable token, you can do it by running:

<pre>http PUT http://192.168.1.10:8080/v1/authentication-token/2/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>

###Deleting tokens

At last, every created token could be deleted if not needed anymore. Deleting tokens is similar process to their retrieving or updating simply replacing GET or PUT methods for a **DELETE** one. Final API call would be as follows:

<pre>http DELETE http://192.168.1.10:8080/v1/authentication-token/2/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>