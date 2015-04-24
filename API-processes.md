#API processes

As stated before, eszone\_haproxy is divided into logical processes following one another in order to deploy HaProxy configuration into production. It is expected from an user, that he or she is issuing API calls in an order corresponding to this:

1. build
2. generate
3. validate
4. deploy

Each of the above mentioned processes usually consists of one or more steps, which are required before proceeding to a next process. If not completed, further steps may fail. For example, you can not validate a configuration file unless you generate it beforehand.

Throughout the wiki pages describing each of the processes, we will build simple HaProxy configuration file, which we will later generate into regular file, validate and finally deploy to a production. Also, httpie application will be used as a client, assuming that API is running at http://192.168.1.10:8080/. 

Continue to a specific process:
1. [Build](https://github.com/erigones/eszone_haproxy/wiki/Building-of-a-configuration-file)

2. [Creation](https://github.com/erigones/eszone_haproxy/wiki/Generating-configuration-file)

3. [Validation](https://github.com/erigones/eszone_haproxy/wiki/Validating-configuration-file) 

4. [Deployment](https://github.com/erigones/eszone_haproxy/wiki/Deploying-configuration-file)
