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
3. Run the sample.
4. Post message to produce
5. You should see logs like below:

## Consume in `RECORD` checkpoint mode

1. Change checkpoint-mode into `RECORD`. 
2. Run sample
3. Post message to produce
4. You should see log like below
```
```

## Consume in `BATCH` checkpoint mode

1. Change `checkpoint-mode` into `BATCH`. 
2. Run sample
3. Post message to produce
4. You should see log like below
```
```

## Consume in `earliest` startPosition

1. change `group` into `cg2`
2. Run sample
3. You should receive all messages sent before.

## Produce in `sync` mode

1. change `spring.cloud.stream.eventhub.bindings.out.producer.sync` into `true`
2. Run sample
3. You should see messages are sent one by one.
