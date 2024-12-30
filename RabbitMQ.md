Notes taken from youtube link: https://www.youtube.com/watch?v=gjH2G-I7uZ0

RabbitMQ is a message publish broker service similar to Kafka, Redis and many more services

It takes 20 minutes to start this service

<img width="956" alt="image" src="https://github.com/user-attachments/assets/21871393-9644-4e1d-9d65-25f02c429bd1" />

<img width="511" alt="image" src="https://github.com/user-attachments/assets/3a8e13e2-8560-4c43-ad4c-64a7f20edb43" />

There are 2 types of brokers:-

<img width="768" alt="image" src="https://github.com/user-attachments/assets/6c4b0ba8-2059-48ed-8058-0007d9272759" />

select single cluster for testing purpose

<img width="772" alt="image" src="https://github.com/user-attachments/assets/5b560d79-2b09-480d-8fc9-8ab4cc6d0f54" />

Below basic lambda will be called from RabbitMQ which will just print the value(message):-

<img width="536" alt="image" src="https://github.com/user-attachments/assets/c9e0bf98-16b4-42ef-8b2c-c6e68cb31edb" />


Once RabbitMQ is up, it will show a URL like this:-

<img width="884" alt="image" src="https://github.com/user-attachments/assets/5d385f55-3db5-42c5-b406-61f348195bd8" />


<img width="955" alt="image" src="https://github.com/user-attachments/assets/b1c3cb2f-31d4-4ec1-bbee-f55965d07182" />


<img width="838" alt="image" src="https://github.com/user-attachments/assets/fbfe24ee-a002-44dd-9b5a-bd2862759891" />


Attach the lambda with MQ as below:-

<img width="628" alt="image" src="https://github.com/user-attachments/assets/b55803cf-4f3d-4924-8396-c7a8c28b5773" />


Now publish a message and it will apprea in CW of lambda:-

<img width="604" alt="image" src="https://github.com/user-attachments/assets/71d3a31b-51ec-457d-86eb-b65070aff0aa" />

Thats it