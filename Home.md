#eszone\_haproxy
## Introduction
Eszone\_haproxy is a Django project covering build, creation, validation and deployment processes of a HAProxy configuration file lifecycle with common API calls. Project is developed as part of a Bachelor's thesis about NFV (Network Functions Virtualization) and divided into two main parts, first being called api\_core and second api\_haproxy. Submodule api\_core provides common functionality like an authentication and various exceptions, while submodule api\_haproxy covers all of the earlier mentioned functionality needed to deploy HAProxy configuration file into production.

A typical use case may include this Django project placed within a HAProxy virtual machine template labeling it a 'loadbalancer'. With the created template you can spawn virtual machines for your customers and then provide them with ways to configure it as they demand later on without need to access a virtual machine using ssh.

Further wiki pages will assume that API is installed on local IP address "192.168.1.10" listening on a port 8080. This is an IP address and port combination used only for example purposes. You should verify networking configuration of your machine before proceeding to hands on examples. All examples are simulated using [httpie](https://pypi.python.org/pypi/httpie) application as a client.


## Table of content
1. [Installation](https://github.com/erigones/eszone_haproxy/wiki/Installation)
2. [API processes](https://github.com/erigones/eszone_haproxy/wiki/API-processes)
    1. [Build](https://github.com/erigones/eszone_haproxy/wiki/Building-of-a-configuration-file)
    2. [Creation](https://github.com/erigones/eszone_haproxy/wiki/Generating-configuration-file)
    3. [Validation](https://github.com/erigones/eszone_haproxy/wiki/Validating-configuration-file) 
    4. [Deployment](https://github.com/erigones/eszone_haproxy/wiki/Deploying-configuration-file)
3. [Authentication](https://github.com/erigones/eszone_haproxy/wiki/Authentication)