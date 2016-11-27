
#Twitter API-> Kafka Cluster -> AsterixDB

Architecture: 
![](https://www.lucidchart.com/publicSegments/view/b649ae94-0a84-445b-bf59-6769e07083df/image.png)

([edit it](https://www.lucidchart.com/documents/edit/be58c356-e643-46ef-8f8b-40fb40616b05?driveId=0B423M7wGZj9dTEN2d1RKYTQ2OEE#))

## Setup Kafka Cluster
1 Start one zookeeper
```
./cloudberry/noah/src/main/resources/kafka-docker/zookeeper/run.sh
```
2 Start kafka node

For each node,
```
cd cloudberry/noah/src/main/resources/kafka-docker/kafka
``` 
Modify config/server.properties:
```
broker.id=0                     #assign a unique broker id to your broker
advertised.listeners=PLAINTEXT://your.host.name:9092     #change your.host.name to your host name
zookeeper.connect=kiwi.ics.uci.edu:2181                  #change your zookeeper's host name

# Change the following two if you have less than 3 brokers
default.replication.factor=2    #set the default replication factor
num.partitions=3                #can't exceed the total number of brokers
```
Run ./run.sh

## Run KafkaProducer
Change script/kafkaProducer.sh accordingly.

Run script/kafkaProducer.sh

Note: Topic will be create automatically if it doesn't exist

## Get data from Kafka and insert into AsterixDB

*****Run twitter/zika/ddl.aql in Asterix **first**
```
sbt "project noah" "edu.uci.ics.cloudberry.noah.kafka.ConsumerZikaStreaming \
-ks 
kafka 'hostname:port'  eg.: "localhost:9092"
-kid 
an id to identify who is consuming the data eg.: "test1"
-axs
 "server:port" for AsterixDB requests
"
```

You can replace the `TwitterFeedStreamDriver` to other Twitter Driver on the project, but make sure to also run the related Consumer
