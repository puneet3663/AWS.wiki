code is present at https://github.com/puneet3663/AWS/tree/main/websocketapi

youtube link is https://www.youtube.com/watch?v=qmi-FuEoK4c


WebsocketAPI supports 2 way communication

In this example, a basic dynamoDB table is created which will just have 1 column - connectionID

This below code will just insert a row in dynamoDB table

<img width="347" alt="image" src="https://github.com/user-attachments/assets/d7b03487-c8e5-4497-bf05-f2effb7e4990" />

The below code will delete the entry from dynamoDB table

<img width="339" alt="image" src="https://github.com/user-attachments/assets/7af5347b-6657-4510-a347-9fc6f78bb838" />


The main final code is actual a live real time dashboard(or chat box) or score update platform

<img width="483" alt="image" src="https://github.com/user-attachments/assets/83ee3252-deaa-4b74-8bf3-7b875802d3a5" />


In this code, scan is mention which is doing scan of all the data in the dynamoDB table
and it is posting messages to all the conenctions

Now when creating a websocket API, below variable is declared. this will tell which route to follow when a client sends the message:-

<img width="715" alt="image" src="https://github.com/user-attachments/assets/03308b3e-5265-4a42-8059-9c7fd6e9ceb9" />

<img width="733" alt="image" src="https://github.com/user-attachments/assets/576a632c-ebbe-47db-8b7e-3b1a6dbdf417" />

2 routes are predefined, one is custom route below:-

<img width="730" alt="image" src="https://github.com/user-attachments/assets/fdd08b1e-804f-457f-9de3-ce6ceb4d2da8" />

<img width="416" alt="image" src="https://github.com/user-attachments/assets/3ed78b87-3596-4afa-bcb1-481971a8cc49" />


<img width="589" alt="image" src="https://github.com/user-attachments/assets/fa3bc4ef-5659-441d-82d5-2282e6788bdf" />


<img width="937" alt="image" src="https://github.com/user-attachments/assets/4d126be7-88d0-4548-a1d8-e781a0651fa1" />

using postman, sending messages to 3 opened websocket url(same url):-

<img width="947" alt="image" src="https://github.com/user-attachments/assets/bcae896e-5856-4e2d-bbdb-21428b30e016" />




