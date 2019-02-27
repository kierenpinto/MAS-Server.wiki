# A quick run down of the structure
Currently MAS Server is split into two different subsystems: Dataserve and Webserve.
In addition, it depends upon a 3rd party MQTT broker SAAS solution. (Currently this is [cloudmqtt](cloudmqtt.com).)
## Dataserve
The job of dataserve is to listen to the MQTT broker and store data in the database. Currently this database is Amazon's DynamoDB, which is a NOSQL database. It also does some light data processing. 
## Webserve
*Description to be added
