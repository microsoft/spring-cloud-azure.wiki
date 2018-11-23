## Produce in default `async` mode and consume in `MANUAL` checkpoint mode and `latest` startPostition

1. Use event hub binder sample as starting point
2. Change `SourceExample` as below to sent many messages once:
```java
    @PostMapping("/messages")
    public String postMessage(@RequestParam String message) {
        IntStream.range(0, 6).forEach(i -> this.source.output().send(new GenericMessage<>(message + i)));
        return message;
    }
```
3. Enable debug level log in application.properties `logging.level.com.microsoft.azure.spring=DEBUG` 
4. Run the sample.
5. Post message to produce
6. You should see logs like below:

```
EventHubTemplate startPosition becomes: LATEST
EventHubTemplate checkpoint config becomes: CheckpointConfig(checkpointMode=MANUAL, checkpointCount=0)
DefaultMessageHandler sync becomes: false
```

`index` header should be out of order
```
GenericMessage [payload=byte[6], headers={index=4, id=96589f7d-45d8-3083-e18b-7f118145db3d, contentType=application/json, timestamp=1542943635113}] sent successfully in async mode
```

```
New message received: 'hello3'
Message 'hello5' successfully checkpointed
```

## Consume in `RECORD` checkpoint mode

1. Change checkpoint-mode into `RECORD`. Remove `checkpointer` parameter
2. Run sample
3. Post message to produce
4. You should see each message checkpointed once like below:

```
EventHubTemplate checkpoint config becomes: CheckpointConfig(checkpointMode=RECORD, checkpointCount=0)
```

```
Consumer group 'cg1' checkpointed {body=hello1, offset=3592, sequenceNumber=38, enqueuedTime=2018-11-23T03:36:21.058Z} on partition 0 in RECORD mode
```

## Consume in `BATCH` checkpoint mode

1. Change `checkpoint-mode` into `BATCH`. Remove `checkpointer` parameter
2. Run sample
3. Post message to produce
4. You should see each message checkpointed once like below:

```
EventHubTemplate checkpoint config becomes: CheckpointConfig(checkpointMode=BATCH, checkpointCount=0)
```

```
Consumer group 'cg1' checkpointed {body=hello1, offset=3592, sequenceNumber=38, enqueuedTime=2018-11-23T03:36:21.058Z} on partition 0 in BATCH mode
```

## Produce in `sync` mode

1. change `spring.cloud.stream.eventhub.bindings.out.producer.sync` into `true`
2. Run sample
3. You should see messages are sent one by one with increasing header `index`.

```
DefaultMessageHandler sync becomes: true
Started DefaultMessageHandler with properties: {sendTimeout=ValueExpression [value=10000], destination=eventhub2, sync=true}
```

## Consume in `earliest` startPosition

1. change `group` into new group and `checkpoint-storage-account` into new account
2. change `spring.cloud.stream.eventhub.bindings.input.consumer.start-position` into `earliest`
2. Run sample
3. You should receive all messages sent before.

```
GenericMessage [payload=byte[6], headers={index=0, id=96589f7d-45d8-3083-e18b-7f118145db3d, contentType=application/json, timestamp=1542943635113}] sent successfully in async mode
```
