
# System description

**Users** have chat conversations in places called chat **rooms**. When one user sends a **message** in the chat room, all users in that same chat room receive the message. Additionally a user can open a private chat room with another user in the same chat room and have one-to-one conversations.

There are three types of chat rooms: default chat rooms provided by the chat system, chat rooms created by users and private user-to-user chat rooms. In turn, these chat rooms are either persistent or temporary.

In the system there are four types of users represented by  the following roles:

- **SYSTEM**: role for the special "system" user.
- **ADMIN**: role for Admin users authorized to manage Application Admin Website.
- **USER**: role for registered users that uses the chat application.
- ~~**GUEST**: role for temporal guest users that uses the application without registering.~~
- **FACILITATOR**: role for registered users that acts as facilitator. dynamize the conversations.

- **GHOST**: role for the special "system" user who takes ownership of objects belonging to a registered user when the user is deleted from the system.

**System** is the role for the special user system, who owns entities like default chat rooms and performs operations from the system application point of view. 

The **admin** role is assigned to admin users that are authorized to manage the Chat Admin Website. 

The **user** role are for users who have registered to use the chat application.

~~**Guest** users are temporary users who use the chat application without registering, they leaves active and lost their nickname when the user closes the application or connection or when a chat inactivity policy is reached.~~

The **facilitator** is the user role that creates chat rooms for **users** and participates in these chat rooms to energize conversations.

Registered users will be able to manage their accounts through the user profile management options.

Registered facilitators will be able to manage their accounts through the user profile management options.

The chat system, its rooms and user accounts will be managed by the administrator user through the admin web site.



# Domain model

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_domain_diagram.png)



# Functionalities

## Chat

~~### FN-1 Guest user sets a nickname~~

~~In the chat client, a guest user enters the nickname to be used temporarily during his chat session. The system will check if the nickname is already in use and if it is available it will allow him to use it.~~

### FN-2 Selecting a chat room

The user selects a chat room in which he/she wants to participate from the list of chat rooms available at that time.

### FN-3 Connect to a chat room

Through an action, like clicking a button or link, the user enters the selected chat room using the established nickname. From that moment on the user is subscribed to the chat room and can participate by sending and receiving messages.

### FN-4 Send a message

Within a chat room, the user can send messages. He will have a place to enter a text and a button to send the message.

The message will be delivered to the server that will incorporate the user as sender in the message and broadcast it to all the participants subscribed to the chat room.

### FN-5 Receive messages
Users in the chat room will receive the messages that participants send to the chat room. These messages will appear in the chat conversation area, where the messages will be displayed sequentially.

### FN-6 Disconnect from a chat room
Through an action, such as clicking a button or a link, the user will leave the chat room in which he/she is. Then the user is unsubscribed from the chat room and can no longer participate by sending or receiving messages.

### FN-7 User sign-up
An user can sign-up to the chat system providing an email, nickname, name, surname and password. The nickname is reserved for use by this user.

### FN-8 User sign-in
An registered user can sign-in in the chat system, to load their nickname.

### FN-9 Forgot password recovery 
An registered user or registered facilitator, can recover their access from a password forgot by a process of sending email to user registered email with temporal access to set a new password.

### FN-10 User can manage their profile
An registerd user can manage their profile data: name, surname, nickname, password.

### FN-11 Multi chat room selector
The users can chat in multiple chats rooms simultaneously. Only a chat room view are active at time, but all others chat rooms are connected and receiving messages from others users.

### FN-12 Registered user can create their own chat rooms
Options and controls that let user to create a chat room, providing the title and description, and adding it into the list of available chat rooms making it available for the other users.
The system will check for the uniqueness of the title chat room.

### FN-13 Admin Web site
The chat system has an Admin Web Site from which the admins users can manage the chat system options and functionalities like manage chat rooms, registered users, messages or logs.

### FN-14 The admin user can access to the admin web site
An admin use can access to the Admin Web Site. There are a default admin user setup in the system. Only the default admin user can create other admin users.

### FN-15 The default admin user manage the other admin users
The default admin user can create other admin users, modify or deactivate admins users.

### FN-16 The admin users manage their profile 
The admin user can edit their name, surname, email, password.

### FN-17 The admins users manage registered users
The admin users can ban/deactivate registered users.

### FN-18 The admin users manage system chat rooms
The admin users can create, modify and deactivate system chat rooms. The rooms created by the admin user are owned by the *System* user.

### FN-19 The admin users view messages
The admin can see the messages stored in database.

### FN-20 System log
A log system of main activities in the system.

### FN-21 The admin users view System log
The admin can review the system log

### FN-22 Facitator sign-up
An Facilitator can sign-up to the chat system providing an email, nickname, name, surname and password. The nickname is reserved for use by this facilitator user. The account is disabled by default, until an Administrator user authorizes access.

### FN-23 Facilitator sign-in
An registered facilitator user that has been authorized by the administrator user can sign-in in the chat system, to load their nickname and set active the options to create new chat rooms.

### FN-24 Facilitator can manage their profile
An registerd user can manage their profile data: name, surname, nickname, password.



# Sequence diagrams 

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_sequence_diagram.png)




# Domains

## Configuration

Configuration are specialiced clases that specifies the configuration of the Spring Boot application and their services. For example it stablishes the broker setup for the WebSocket service in several aspects like their security configuration, the connection endpoint or the prefixes of endpoints for susbribe/publish and for send messages.

Configuration Classes implements specific interfaces for specialized configuration areas, and it is an alternative to the configuration implemented and expressed via XML.

## Security

Spring Security is a framework that focuses on providing both authentication and authorization to Java applications. 

The chat application uses JWT (JSON Web Tokens) to provide authentication and authorization.


## RestController

In a Spring Boot application, the RestController acts as the presentation layer responsible for handling incoming HTTP requests. It receives requests from clients, processes them, and returns responses as RESTful web services. This component typically maps HTTP methods (GET, POST, PUT, DELETE) to specific methods and serves as a bridge between the client and the application's core logic.

## Controller
The Controller in Spring Boot serves as the intermediary between the user interface (e.g., a web page) and the application's backend.

It processes user input, triggers corresponding actions, and orchestrates the flow of data. Controllers often contain business logic and route requests to the appropriate services for further processing.

## Service
The Service layer encapsulates the application's core business logic and domain-specific operations. 

It serves as the intermediary between controllers and repositories, handling the application's high-level functionality. Services are responsible for implementing and managing the business rules and application-specific operations, ensuring separation of concerns within the application.

## Repository
The Repository layer in Spring Boot is responsible for data access and database interactions. It abstracts the underlying data source (e.g., a database) and provides methods for CRUD operations.

It typically uses technologies like JPA, Hibernate, or Spring Data to simplify data access and management, promoting database abstraction and data integrity.

## Model
The Model represents the data structure of the application, defining the object's attributes and relationships. It often corresponds to database entities and is used for data storage and retrieval.

In Spring Boot, Models are often annotated with JPA or Hibernate annotations to facilitate database mapping and object-relational mapping (ORM).


## Utilities
Utilities are helper classes or methods that provide reusable functionalities to various parts of the application. In Spring Boot, utilities can encompass a wide range of tasks, such as data validation, date/time formatting, encryption, or custom data transformations. They help streamline code, improve code reusability, and enhance the overall maintainability of the application.



# Navigation diagram

[!][TODO: Thymeleaf Admin website navigation]



# Model

## Room 

```
    private long id 
    private String uuid
    private String title
    private String description
    private User owner
    private Instant createdAt
    private Instant updatedAt
    private List<Message> messages 
```

## User

```
    private long id
    private String uuid
    private Role role 
    private String name
    private String surname
    private String nickname
    private String email
    private boolean active
    private Instant createdAt
    private Instant updatedAt
    private List<Room> rooms
    private List<Message> messages
   
```

## Message

```
    private long id; 
    private String uuid; 
    private User user;
    private Room room;
    private String content;   
    private Instant createdAt;     
```



# Class diagram

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_class_diagram.png)




# DB diagram

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_database_diagram.png)


# Security

The Security is managed by JSON Web Tokens (JWT). A pair of RSA PEM-encoded PKCS#8 asymmetric keys are need to be configured in the environment.

To generate the development asymmetric keys, use your preferred manual method or by executing the script provided in:

```
src/main/resources/security/scripts/gen_asymmetric_keys.sh
```

Open a terminal in your IDE or project home and execute:

```
   $ cd src/main/resources/security/scripts/
   $ ./scripts/gen_asymmetric_keys.sh
```

# Endpoints

## WebSockets

- Register/Connect to the Chat WebSocket service (handshake)

    (*) use the `ws` protocol to request the WebSocket connection

```
/chat-websocket-service

```
Examples:

```
ws://exampledomain.com/chat-websocket-service
```
```
ws://localhost:8080/chat-websocket-service
```

Endpoints to consume the Chat services:


- Publish/Subscribe (broadcast to multiple consumers)

```
/topic/{room}
```

- Point to Point (unique consumer)

```
/queue/{room}
```

- Send message

```
/app/chat/{room}
```


[!][TODO: Considere use WebSockets to populate default system rooms instead of using REST API]


## REST API Endpints
[!][TODO REST API for some aux operations, for example expose a list of default system rooms, but consider to implement this aux solutions using WebSockets]

### Security Authentication / Authorization

**Authenticate and Get JSON Web Token**

```
curl -XPOST user:password@localhost:8080/api/v1/login
```

**Use a resoure with the obtained token to Authorization**

For example, get all rooms:

```
curl -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/rooms
```

An example to post a room creation:

```
curl -v \
     -d '{"id":null,"uuid":null,"title":"Nature","description":null,"owner":null,"createdAt":null,"updatedAt":null}' \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X POST http://localhost:8080/api/v1/rooms
```


### Room CRUD


**GET all rooms**
```
curl -v \
     -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/rooms
```

**GET room with id 6**
```
curl -v \
     -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/rooms/6
```

**GET room with uuid f9f270d2-7879-4ae8-b2da-87f16108df55**
```
curl -v \
     -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/rooms/f9f270d2-7879-4ae8-b2da-87f16108df55
```

**POST room create**

```
curl -v \
     -d '{"title":"Nature","description":"Love Nature","owner":null}' \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X POST http://localhost:8080/api/v1/rooms
```

To facilitate development executions, a file resource can be used containing the json data.

**room.json** file for the POST create test:
```
{
    "title":"Nature",
    "description":"Love Nature",
    "owner":null
}
```

```
curl -v \
     -d @room.json \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X POST http://localhost:8080/api/v1/rooms
```

**PATCH room update**

```
curl -v \
     -d '{"id":2, "title":"Code","description":"We Love Code!!!!"}' \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X PATCH http://localhost:8080/api/v1/rooms/2
```

**room_patch.json** file for the PATCH update test:

```
{
    "id": 2,
    "title":"Code",
    "description":"We Love Code!!!!"
}
```

```
curl -v \
     -d @room_patch.json \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X PATCH PATCH http://localhost:8080/api/v1/rooms/2
```

**DELETE room delete with id 53**
```
curl -v \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X DELETE http://localhost:8080/api/v1/rooms/53
```

**DELETE room delete with uuid f9f270d2-7879-4ae8-b2da-87f16108df55**
```
curl -v \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X DELETE http://localhost:8080/api/v1/rooms/f9f270d2-7879-4ae8-b2da-87f16108df55
```

### User CRUD

**GET all Users**

```
curl -v \
     -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/users
```

**GET user with id 8**
```
curl -v \
     -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/users/8
```

**GET user with uuid d27870e8-7da9-4168-b2d7-85fa61b8ef42**
```
curl -v \
     -H 'Accept: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NDczNiwiaWF0IjoxNzAyODk0NzM2LCJzY29wZSI6ImFwcCJ9.T_M5UQDlk9_rVTjkN8a1jse0ixtyZLahyVab0tqdcNJHd8jynPAs32vMdam2fFWmoMwl0pFsaeid-jApwCFh2oY3ZclsnWZ5mPdK4tIazEbbWLO8os1MCX9tKmXoY70bIf53wE2NQ31_U83uWDL3uea8Ic6BwgexZce8RjXWKrgxwxKA55U3R2ZYE0sdtme0iR64dZnPgZFGye2Qv_OAiMoEed7L82QLevE1mTpNJeyALE-0nmGTS5EPcurqp2buqDNazpJylZSSv3R1aHtG7Z17dTxd2J37mxZp43sMdY5XE5Z2Y6zBdHuhrxZyWyd06stiluGvUcl7wG_WTkElow" \
     http://localhost:8080/api/v1/users/d27870e8-7da9-4168-b2d7-85fa61b8ef42
```

**POST user create**

```
curl -v \
     -d '{"role":"USER", "name":"Dummy", "surname":"Bot","nickname":"SuperDummy","email":"dummy@email.com"}' \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X POST http://localhost:8080/api/v1/users
```

**user.json** file for the POST create test:
```
{
    "role":"USER",
    "name":"Dummy",
    "surname":"Bot",
    "nickname":"SuperDummy",
    "email":"dummy@email.com"
}
```

```
curl -v \
     -d @user.json \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X POST http://localhost:8080/api/v1/users
```

**PATCH user update**

```
curl -v \
     -d '{"name":"David","surname":"Rosemary"}' \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X PATCH http://localhost:8080/api/v1/users/6
```

**user_patch.json** file for the PATCH update test:

```
{
    "name":"David",
    "surname":"Rosemary"
}
```

```
curl -v \
     -d @user_patch.json \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X PATCH http://localhost:8080/api/v1/users/6
```

**DELETE user delete with id 27**

```
curl -v \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X DELETE http://localhost:8080/api/v1/users/27
```

**DELETE user delete with uuid d27870e8-7da9-4168-b2d7-85fa61b8ef42**

```
curl -v \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidXNlciIsImV4cCI6MTc4OTI5NTg2OSwiaWF0IjoxNzAyODk1ODY5LCJzY29wZSI6ImFwcCJ9.uWpIBr6NZGVRdMuZZlWdmGFaDPzjtPpHB1IGEE_VbGeLyqv6Y11Gby1y34rbdEj7hkRrzPyi8nMyNGeHxqlxiuolEAzonyE5DwzLLATOjncEiz64nnUYpkzfh0eyAQhT-FMcug35STuLJDEdvbvD-pgrKaXubp11vFuO0Szz7lGvZLbAK7SEc1oebXZZXKQxKwosM66EQQrI6FYgyUzglMFlfEtUQbFzHBexHfVKYLLg0f8xwShqb8_D5nnJoSGUK194EQmmMRz9UogsFhEBLvMMhub0ViORiYWo4HJRIRSzByoVus-UiNAlNIymhufBzwIlZkiRtgbxRZOBwnY-Rg" \
     -X DELETE http://localhost:8080/api/v1/users/d27870e8-7da9-4168-b2d7-85fa61b8ef42
```


## Website Endpoints 

### Common 

| Verb | URL Pattern | Action |
|------|-------------|--------|
| GET | /admin | Admin home page|

### Rooms CRUD

| Verb | URL Pattern | Action |
|------|-------------|--------|
| GET | /rooms | rooms#index |
| GET | /rooms/new | rooms#getNew |
| GET | /rooms/{id} | rooms#show |
| POST | /rooms | rooms#create |
| GET | /rooms/{id}/edit | rooms#edit |
| PATCH | /rooms/{id} | rooms#update |
| DELETE | /rooms/{id} | rooms#destroy |



