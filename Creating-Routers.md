`th2-common-py` provides access to several routers - classes which are used for communicating between `th2` components.

We can gain access to routers via properties of created instance of `CommonFactory` class, e.g.:
```
message_parsed_batch_router = factory.message_parsed_batch_router
message_raw_batch_router = factory.message_raw_batch_router
message_group_batch_router = factory.message_group_batch_router
event_batch_router = factory.event_batch_router
grpc_router = factory.grpc_router
```

`message_parsed_batch_router` is working with `MessageBatch` <br>
`message_raw_batch_router` is working with `RawMessageBatch` <br>
`message_group_batch_router` is working with `MessageGroupBatch` <br>
`event_batch_router` is working with `EventBatch` <br>
`grpc_router` is used for `gRPC`

See [th2-grpc-common](https://github.com/th2-net/th2-grpc-common/blob/master/src/main/proto/th2_grpc_common/common.proto "common.proto") for details.
