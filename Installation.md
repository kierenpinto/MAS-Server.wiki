# A quick run down of the structure
Currently MAS Server is split into two different subsystems: Dataserve and Webserve.
In addition, it depends upon a 3rd party MQTT broker SAAS solution. (Currently this is [cloudmqtt](cloudmqtt.com).)
## Dataserve
The job of dataserve is to listen to the MQTT broker and store data in the database. Currently this database is Amazon's DynamoDB, which is a NOSQL database. It also does some light data processing. 
## Webserve
*Description to be added
# Installation
1. Clone the repository. Make sure you do this on a Ubuntu based system. 
2. Install the dependancies using pipenv install

# Running the server:
## Dataserve:
```
python data_serve.py 
```
or
```
python3 data_serve.py
```
depending on your configuration of your computer's environment.
## Webserve:
```
python3 serve.py
```