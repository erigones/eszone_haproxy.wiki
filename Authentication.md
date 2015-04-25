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

##Getting documentation - OPTIONS

##Managing tokens - GET/POST/PUT/DELETE

##Authenticating

From now on, you can make HTTP requests with an authentication.token field in them, assuming you have created first token by a hand. Example request would be:

<pre>http GET http://192.168.1.10:8080/v1/authentication-token/ authentication.token=e4f328ef-a5ec-4964-9141-65839f380c29</pre>

If you do not havegeneration of a master token is accessible after running `python manage.py migrate` and submoduling an api\_core app.

`python manage.py shell`

then, enter below listed commands in a sequence

```python
    > from api_core.models import SimpleTokenAuthModel
    > token = SimpleTokenAuthModel()
    > token.save()
    > print token.token_uuid
```