# Configuration

Elasticsearch just works out of the box. It follows a design paradigm called _Convention over Configuration_ to work with defaults. We can tweak the configuration according to our needs and indeed you are expected to change them especially if you are working in production environments

## Starting a Second Node

If you wish to start a second node on your machine with the same binary, you have two options: 
- Set the path.data and path.logs to second node directory paths respectively
- Add a node configuration in a separate directory and run using ES_PATH_CONF variable

> Running a second node on the same machine is not encouraged

### Providing the Paths
```
elasticsearch -Epath.data=c:\dev\temp\data -Epath.logs=c:\dev\temp\logs
```

### Using `ES_PATH_CONF`
Create a node_conf directory, with all the relevant setting files (elasticsearch.yml, jvm options, log4j settings). On your installation directory, specify the path to this directory using the `ES_PATH_CONF` when executing the binary. Elasticsearch will pick up the configuration from this directory and run the node.
```
ES_PATH_CONF=node2_conf ./elasticsearch
```
where node2_config if your configuration settings directory for node2
