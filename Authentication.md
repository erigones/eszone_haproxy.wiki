#Authentication

##Introduction

##Getting documentation - OPTIONS

##Managing tokens - GET/POST/PUT/DELETE

##Authenticating

Currently, authentication from the api\_core application is not integrated into api\_haproxy. If you plan to
use api\_haproxy in a private network behind NAT and firewalls, there is probably no need to have an authentication 
enabled at all. On the other hand, if you plan to have some kind of authentication, here are steps to integrate the 
simple token authentication from api_core application:

- submodule api\_core into your Django project

`git submodule add *repository-link*`

- import permissions and authentication modules by adding following lines to the top of a views.py file

```python
    from rest_framework.permissions import IsAuthenticated
    from api_core.authentication import SimpleTokenAuthentication
```

- add permissions and authentication classes as attributes to each APIView you want to authenticate. For example:

```python
    class TestAuthView(APIView):
        authentication_classes = (SimpleTokenAuthentication, )
        permission_classes = (IsAuthenticated, )
```

From now on, you can make HTTP requests with an authentication.token field in them, assuming you have created first token 
by hand.

- generation of a master token is accessible after running `python manage.py migrate` and submoduling an api\_core app.

`python manage.py shell`

then, enter below listed commands in a sequence

```python
    > from api_core.models import SimpleTokenAuthModel
    > token = SimpleTokenAuthModel()
    > token.save()
    > print token.token_uuid
```