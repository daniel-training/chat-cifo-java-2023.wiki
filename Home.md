

Welcome to the **Chat project** wiki!

# Project Summary

The purpose of this project is the creation of a chat system. The system is distributed in three main components:

- A SPA (Single-page application) based on **React** that runs the chat environment and is consumed by users through a web browser.
- An administration website, which uses **Thymeleaf** for its rendering and whose purpose is the maintenance and management of the rooms and users of the chat system through **CRUD** operations.
- A **Spring Boot** application that serves both, the **React** application clients by synchronizing chats and other necessary functionalities, and the administration website in **Thymeleaf** for operations functionality **CRUD** and its data persistence.

The communications of the chat functionality between the **React** client application and the **Spring Boot** server application are performed using **WebSockets**. While other data provision, such as the rooms predefined by the system, are delivered through a **REST API**. The administration website in **Thymeleaf** is implemented within the **Spring Boot** application that renders the pages based on **HTTP request/response** cycles.

# Repositories

Spring Boot Server Application. Thymeleaf Admin Website.

```
https://github.com/daniel-training/chat-cifo-java-2023
```

React Application

```
https://github.com/NicoOgno/chat_client_React_StompJs
```

Documentation

```
https://github.com/daniel-training/chat-cifo-java-2023/wiki
```

# Domain model

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_domain_diagram.png)

# Sequence diagrams 

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_sequence_diagram.png)

# Navigation diagram

[!][TODO: Thymeleaf Admin website navigation]

# Class diagram

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_class_diagram.png)


# System description

**Users** have chat conversations in spaces called chat **rooms**. When one user sends a **message** in the chat room, all users in that same chat room receive the message. Additionally a user can open a private chat room with another user in the same chat room and have one-to-one conversations.

There are three types of chat rooms: default chat rooms provided by  by the chat system, chat rooms created by users and private user-to-user chat rooms. In turn, these chat rooms are either persistent or temporary.

In the system there are four types of users represented by  the following roles:

- **SYSTEM**: role for the special "system" user.
- **ADMIN**: role for Admin users authorized to manage Application Admin Website.
- **USER**: role for registered users that uses the application.
- **GUEST**: role for temporal guest users that uses the application without registering.

**System** is the role for the special user system, who owns entities like default chat rooms and performs operations from the system application point of view. 

The **admin** role is assigned to admin users that are authorized to manage the Chat Admin Website. 

The **user** role are for users who have registered to use the application, this gives the user some advantages for the application use, as reserved nickname and create their own chat rooms 

**Guest** users are temporary users who use the chat application without registering, they leaves active and lost their nickname when the user closes the application or connection or when a chat inactivity policy is reached.

Registered users will be able to manage their accounts through the user profile management options of the admin website.

The chat system, its rooms and user accounts will be managed by the administrator user through the admin web.

# Functionalities

## Chat

### FN-1 Guest user sets a nickname

In the chat client, a guest user enters the nickname to be used temporarily during his chat session. The system will check if the nickname is already in use and if it is available it will allow him to use it.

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


# Domains

## Configuration

Confituration are specialiced clases that specifies the configuration of the Spring Boot application and their services. For example it stablishes the broker setup for the WebSocket service in several aspects like their security configuration, the connection endpoint or the prefixes of endpoints for susbribe/publish and for send messages.

Configuration Classes implements specific interfaces for specialized configuration areas, and it is an alternative to the configuration implemented and expressed via XML.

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

# DB diagram

![](https://github.com/daniel-training/chat-cifo-java-2023/blob/main/resources/wiki/images/uml_database_diagram.png)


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

### Room CRUD


**GET all rooms**
```
curl -v http://localhost:8080/api/v1/rooms
```

**GET room with id 6**
```
curl -v http://localhost:8080/api/v1/rooms/6
```

**GET room with uuid f9f270d2-7879-4ae8-b2da-87f16108df55**
```
curl -v http://localhost:8080/api/v1/rooms/f9f270d2-7879-4ae8-b2da-87f16108df55
```

**POST room create**

**room.json** file for the POST create test:
```
{
    "id":null,
    "uuid":null,
    "title":"Nature",
    "description":null,
    "owner":null,
    "createdAt":null,
    "updatedAt":null
}
```

```
curl -v -d @room.json -H 'Content-Type: application/json' -X POST http://localhost:8080/api/v1/rooms
```

**PATCH room update**

**room_patch.json** file for the PATCH update test:
```

{
    "title":"Code",
    "description":"Love Code!!!!"
}
```
```
curl -v -d @room_patch.json -H 'Content-Type: application/json' -X PATCH http://localhost:8080/api/v1/rooms/2
```

**DELETE room delete with id 53**
```
curl -v -X DELETE http://localhost:8080/api/v1/rooms/53
``````

**DELETE room delete with uuid f9f270d2-7879-4ae8-b2da-87f16108df55**
```
curl -v -X DELETE http://localhost:8080/api/v1/rooms/f9f270d2-7879-4ae8-b2da-87f16108df55
``````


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



# Product Backlog
| Id | Item | Priority | Effort | Sprint | Status |
|---:|------|----------|--------|:------:|--------|
| 1 | Basic Spring Boot Application : WebSockets chat, REST API rooms, Admin Website Room CRUD | | | 1 | done |
| 2 | Basic Chat React Application: WebSockets chat, temporal users, one room at time per user, Preconfigured rooms selection. | | | 1 | done |
| 3 | Basic Admin Website: CRUD for chat system preconfigurated Rooms | | | 1 | (*) Admin Website Role member leaves 2023/10/30 |
| 4 | Users can chat in multiple rooms at same time |  |  |  |  |
| 5 | Improve style & look
| 5 | Users can signup and own their nickname |  |  |  |  |
| 6 | Users can create own public rooms |  |  |  |  |
| 7 | Admin can ban users |  |  |  |  |
| 8 | Chats can be persisted in DB |  |  |  |  |
| 9 | Users can create own private rooms |  |  |  |  |
| 10 | Users can directly send an email to communicate their private rooms |  |  |  |  |
| 11 | Users can create own private rooms |  |  |  |  |



# Sprint Backlog

> **NOTE:**
> 
> *PBI: Product Backlog Item id.
> 
> What = PBI, How = Task, Much = Effort, Who = Who, When = done > date in sprint title



## Sprint 0 - [2023-10-27]
 
| PBI | Task | Effort | Who | status | Comments |
|-----|------|--------|-----|--------|----------|
| N/A | Analisys, Architecture, deploy options | | Team | Done |  |
| N/A | Research AWS. Lambda, Gateway, DynamoDB  | | Team | Done |  |
| N/A | Sandbox AWS   | | Team |  |  |
| N/A | Research WebSockets server side (Spring Boot) | | Dani | Done | |
| N/A | Sandbox WebSockets server side (Spring Boot) | | Dani | Done | Sandbox src: [chat-proto](https://github.com/daniel-training/chat-proto.git) <br/> (*) main & develop branch |
| N/A | Research WebSockets client side (JS / React) | | Nico | Done | |
| N/A | Sandbox WebSockets client side (JS / React) | | Nico | Done | |
| N/A | Research Thymeleaf | | Jordi | Done | |
| N/A | Sandbox Thymeleaf | | Jordi | Done | |
| N/A | Research Spring Boot JPA | | Dani | Done | |
| N/A | Research H2 Database | | Dani | Done | |
| N/A | Sandbox Spring Boot persistence JPA, H2 DB | | Dani |  | |
| N/A | Project Wiki initial version| | Dani | Done | |
| N/A | Wiki complete TODO sections, provide TODO diagrams  | | Team |  | (*) Breakdown distributing assignments |


## Sprint 1 - [2023-11-03]

### Goal

>**Basic Chat with core funtionality**
>
> React, Thymeleft, Spring Boot, WebSockets and REST to provide Chat for multiple users. They can enter one room at a time and available rooms are provided as system default rooms. System default rooms are managed (CRUD) on the administration website. 

### Time Table
[TODO: Using the hour as a unit to estimate effort. Consider s,m,l,xl or fibo, but we have no previous metrics to rely on and the sprints are very short with afew hours]

|                    |     | Mon | Tue | Wed | Thu | Fri | TOTAL |
|--------------------|-----|----:|----:|----:|----:|----:|------:|
| **Nico Ogno**      | Class dev time <br /> Home dev time|  | <br /> 3h |  | <br /> 3h | <br /> 2h | **8h** |
| **Daniel Vázquez** | Class dev time <br /> Home dev time | <br /> 2h | 1h <br /> 2h | <br /> 2h| 1.5h <br /> 2h | 1.5h <br /> 2h | **14h**  |
| **TOTAL**          |  |  |  |   |   |   | **22h**  |   


### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
| 1 | Implement Room, Message and User Models | 0.5h  | Dani | done  |   |
| 1 | Implement Controller for WebSocket | 0.5h | Dani | done  |   |
| 1 | Implement WebSocktet Configuration | 0.5h  | Dani | done  |   |
| 1 | Implement Room Controller CRUD Admin website  | 1h  | Dani  |   | (*) Admin Website Role member leaves 2023/10/30. <br /> - Moving effort to REST API  |
| 1 | Implement Room Service CRUD  | 2h | Dani | done |  |
| 1 | Implement Room Repository CRUD   | 2h | Dani | done  |  |
| 1 | Create/Configure Chat DB on H2 DB | 1h  | Dani | Done  |   |
| 1 | Create Table Rooms, Users and Messages on DB  | 0.5h | Dani | Done  |   |
| 3 | Implement Thymeleaf templates for Room CRUD Admin Website   | 4h  | Jordi |   | (*) Admin Website Role member leaves 2023/10/30  |
| 2 | Define React Structure | 0.5h | Nico | done |   |
| 2 | Implement App State management  | 2h | Nico | done  |   |
| 2 | Create Room and Message components | 2.5h  | Nico | done  |   |
| 2 | Connect React with Server | 1h | Nico | done  |   |
| 2 | Create Features and Functionalities | 2h | Nico | Done  |   |
|   | **TOTAL** | **20h** |  |  |  |



## Sprint 2 - [2023-11-10]

### Goal

>**Basic Chat with core funtionality**
>
> React with Stomp.js, Spring Boot REST api for room entity admin, database room, user, messages one-to-many relations. 

### Time Table
[TODO: To estimate effort consider s,m,l,xl or fibo, but we have no previous metrics to rely on and the sprints are very short with afew hours]

### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
| 1 | Implement dummy data utils |   | Dani | done  |   |
| 1 | Implement REST API rooms |   | Dani | done  |   |
| 1 | Implement room, user, message database one-to-may relations  |   | Dani | done  |   |
| 1 | Documentation, UML , maintain and enhance sections |   | Dani | done  |   |
| 2 | Implement react app with Stomp.js  |  | Nico | done  |




# Roles

|Team from 2023-10-30 to 2023-11-10|||
|---|---|---|
| SPA React Application | **Nico Ogno** | |
| Admin Website Thymeleaf | **Team** | |
| Spring Boot Application | **Daniel Vázquez** | |


|Team from 2023-10-11 to 2023-10-30|||
|---|---|---|
| SPA React Application | **Nico Ogno** | |
| Admin Website Thymeleaf | **Jordi C. Ruiz** | (*) Leaves 2023/10/30|
| Spring Boot Application | **Daniel Vázquez** | |

