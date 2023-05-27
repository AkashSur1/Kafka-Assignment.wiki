# Kafka Project 1

Download Data Link -> https://github.com/shashank-mishra219/Confluent-Kafka-Setup/blob/main/restaurant_orders.csv

Complete the given below task to finish this assignment.

1. Setup Confluent Kafka Account
<img width="960" alt="image" src="https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/9d1de842-6300-4a52-9647-e59d5a2920c5">

2. Create one kafka topic named as "restaurent-take-away-data" with 3 partitions
<img width="397" alt="image" src="https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/aee18567-f3b3-4e13-a435-f34557151070">
<img width="505" alt="image" src="https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/f3a5809a-7a32-43cd-8b37-0e57c4417886">

3. Setup key (string) & value (json) schema in the confluent schema registry
![image](https://github.com/AkashSur1/Kafka-Assignment/assets/113322732/503204d5-63a0-4679-b7e4-9bb1a72e1d71)

Setup key and value schema in the Confluent Schema Registry:

In the Confluent Cloud or Confluent Platform, set up the schema registry and configure it to use Avro or JSON schemas.
Define the key schema as a string type and the value schema as JSON.
Make sure to note the schema registry URL and the subject name for your schema.

Write a Kafka producer program:

Choose a programming language such as Python and install the necessary Kafka client library (e.g., confluent-kafka-python).
Read the restaurant data from the CSV file using a CSV parsing library (e.g., csv module in Python).
Fetch the latest version of the schema and schema string from the schema registry using its API.
Use the retrieved schema for data serialization and publish the records to the Kafka topic.

Publish data using a dynamic key:

Generate a dynamic key for each record in your producer code. The key can be a unique identifier or any relevant data from the record itself.
Publish each record to the Kafka topic using the dynamic key and serialized value.

Write Kafka consumer code:

Again, choose a programming language such as Python and install the Kafka client library.
Fetch the latest version of the schema and schema string from the schema registry using its API.
Implement a Kafka consumer that subscribes to the "restaurent-take-away-data" topic and consumes records.
Deserialize the records using the retrieved schema and schema string.
Print the consumed records to the terminal.

a.) Different group IDs:

Create two separate consumer code files (e.g., kafka_consumer_1.py and kafka_consumer_2.py).
In each consumer code file, configure the consumer with a different group.id.
Set the auto.offset.reset property to "earliest" in both consumers to consume from the beginning of the topic.
Run each consumer code from different terminals and observe how many records each consumer consumes and prints.

b.) Same group ID:

Create two separate consumer code files with the same group ID.
Again, set the auto.offset.reset property to "earliest" in both consumers.
Run each consumer code from different terminals and observe how many records each consumer consumes and prints.

Write a Kafka consumer to create the "output.csv" file:

Create another Kafka consumer code file.
Configure it to consume from the "restaurent-take-away-data" topic, using the appropriate group ID.
Deserialize the records using the schema retrieved from the schema registry.
Append the consumed records to a CSV file named "output.csv".