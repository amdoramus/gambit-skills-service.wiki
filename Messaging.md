## Kafka
The Question Bucket leveraged Kafka to publish message streams to certain topics and enable asynchronous communications between services.  Any service that subscribes to these topics will be notified whenever a topic is published or updated.

### Receiver
The receiver class has a method lookUpBucketIdFromSkills that specifies that Kafka needs to watch for the topic "bucket.create.id.t". Whenever Kafka notices that the topic is updated it will call the addBucket method from the BucketService so that a new bucket will be created in the database for later processing.