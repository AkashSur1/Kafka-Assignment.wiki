# Kafka Project 1

Download Data Link -> https://github.com/shashank-mishra219/Confluent-Kafka-Setup/blob/main/restaurant_orders.csv

Complete the given below task to finish this assignment.

1. Setup Confluent Kafka Account
<img width="960" alt="image" src="https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/9d1de842-6300-4a52-9647-e59d5a2920c5">

2. Create one kafka topic named as "restaurent-take-away-data" with 3 partitions
<img width="397" alt="image" src="https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/aee18567-f3b3-4e13-a435-f34557151070">
<img width="505" alt="image" src="https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/f3a5809a-7a32-43cd-8b37-0e57c4417886">

3. Setup key (string) & value (json) schema in the confluent schema registry

4. Write a kafka producer program (python or any other language) to read data records from restaurent data csv file, 
   make sure schema is not hardcoded in the producer code, read the latest version of schema and schema_str from schema registry and use it for
   data serialization.
5. From producer code, publish data in Kafka Topic one by one and use dynamic key while publishing the records into the Kafka Topic
6. Write kafka consumer code and create two copies of same consumer code and save it with different names (kafka_consumer_1.py & kafka_consumer_2.py), 
   again make sure lates schema version and schema_str is not hardcoded in the consumer code, read it automatically from the schema registry to desrialize the data. 
   Now test two scenarios with your consumer code:
    a.) Use "group.id" property in consumer config for both consumers and mention different group_ids in kafka_consumer_1.py & kafka_consumer_2.py,
        apply "earliest" offset property in both consumers and run these two consumers from two different terminals. Calculate how many records each consumer
        consumed and printed on the terminal
    b.) Use "group.id" property in consumer config for both consumers and mention same group_ids in kafka_consumer_1.py & kafka_consumer_2.py,
        apply "earliest" offset property in both consumers and run these two consumers from two different terminals. Calculate how many records each consumer
        consumed and printed on the terminal
        
7. Once above questions are done, write another kafka consumer to read data from kafka topic and from the consumer code create one csv file "output.csv"
   and append consumed records output.csv file