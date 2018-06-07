## Kafka
The Skills Service Bucket utilized Kafka to listen to message streams that would keep the service notified any time a new bucket was created in the Question Bucket service.  Any time the topic is updated the service will be notified and will run another iteration of the same method specified.

### Receiver
The receiver class has a method lookUpBucketIdFromSkills that specifies that it needs to watch for the topic "bucket.create.id.t". Whenever Kafka notices that the topic is updated it will call the addBucket method from the BucketService so that a new bucket will be created in the database for later processing.