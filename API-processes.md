#API processes

As stated before, eszone\_haproxy is divided into logical processes following one another in order to deploy HaProxy configuration into production. It is expected from an user, that he or she is issuing API calls in an order corresponding to this:

1. build
2. generate
3. validate
4. deploy

Each of the above mentioned processes usually consists of one or more steps, which are required before proceeding to a next process. If not completed, further steps may fail. For example, you can not validate a configuration file unless you generate it beforehand.

Throughout 