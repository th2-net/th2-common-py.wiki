To start working with `th2-common-py` we need to create instance of `CommonFactory` class, which is used to access main functionality.

Firstly, we need to import it in our code:
```
from th2_common.schema.factory.common_factory import CommonFactory
```

After that we can create an instance of imported class by choosing one of the following options:
1. Create factory with configs from default path (`/var/th2/config/`):
    ```
    factory = CommonFactory()
    ```
2. Create factory with configs from specified directory path:
    ```
    factory = CommonFactory(config_path=...)
    ```
3. Create factory with configs from specified file paths:
    ```
    factory = CommonFactory(rabbit_mq_config_filepath=...,
                            mq_router_config_filepath=...,
                            grpc_router_config_filepath=...,
                            cradle_config_filepath=...,
                            prometheus_config_filepath=...,
                            custom_config_filepath=...)
    ```
4. Create factory with configs from command line arguments (`sys.argv`):
    ```
    factory = CommonFactory.create_from_arguments()
    ```
5. Create factory with configs from specified arguments:
    ```
    factory = CommonFactory.create_from_arguments(args)
    ```
    You can use one of the following groups of arguments. Arguments from different
    groups cannot be used together. 
    
    The first group:
    * `--rabbitConfiguration` - path to json file with RabbitMQ configuration
    * `--messageRouterConfiguration` - path to json file with configuration for MessageRouter
    * `--grpcRouterConfiguration` - path to json file with configuration for GrpcRouter
    * `--cradleConfiguration` - path to json file with configuration for Cradle
    * `--prometheusConfiguration` - path to json file with configuration for prometheus metrics server
    * `--customConfiguration` - path to json file with custom configuration
    
    The second group:
    * --namespace - the namespace in Kubernetes to search config maps
    * --boxName - the name of the target th2 box placed in the specified Kubernetes namespace
    * --contextName - the context name to search connect parameters in Kube config
    
    Their usage is discovered further.
    
6. Create factory with a namespace in Kubernetes and the name of the target th2 box from Kubernetes:
    ```
    factory = CommonFactory.create_from_kubernetes(namespace, box_name)
    ```
    It also can be called by using `create_from_arguments(args)` with arguments `--namespace` and `--boxName`.
    
7. Create factory with a namespace in Kubernetes, the name of the target th2 box from Kubernetes and the name of context to choose the context from Kube config: 
    ```
    factory = CommonFactory.create_from_kubernetes(namespace, boxName, contextName);
    ```
    It also can be called by using `create_from_arguments(args)` with arguments `--namespace`, `--boxName` and `--contextName`. 
    ContextName parameter is `None` by default; if it is set to `None`, the current context will not be changed.
