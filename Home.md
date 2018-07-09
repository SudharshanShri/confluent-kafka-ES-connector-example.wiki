Welcome to the confluent-kafka-ES-connector-example wiki!

Here I have just tried to create a working copy of confluent kafka elastic search connector. This connector will keep listening to the kafka for 20 seconds and if no data is received for 20 seconds then the process stops. If the data is fed into queue for a time range of less than 20 seconds then it will be automatically pushed into elastic search. 

Before checking out this project please check out the following projects and build them in the same order so as to locally set up all the related jars for this project to work.

https://github.com/confluentinc/kafka-connect-storage-common/wiki/FAQ
