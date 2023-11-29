
# Roles

|Team from 2023-11-15 to 2023-12-15|||
|---|---|---|
| SPA React Application | **Nico Ogno** | |
| Spring Boot Application | **Daniel Vázquez** | |
| Business |**Dulce Morín**| |
| User Interface | **Sara Villanueva** | |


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



# Product Backlog
| Id | Item | Priority | Effort | Sprint | Status |
|---:|------|----------|--------|:------:|--------|
| 1 | Basic Spring Boot Application : WebSockets chat, REST API rooms, Admin Website Room CRUD | | | 1 | done |
| 2 | Basic Chat React Application: WebSockets chat, temporal users, one room at time per user, Preconfigured rooms selection. | | | 1 | done |
| 3 | Basic Admin Website: CRUD for chat system preconfigurated Rooms | | | 1 | (*) Admin Website Role member leaves 2023/10/30 |
| 4 | Users can chat in multiple rooms at same time |  |  |  |  |
| 5 | Improve style & look
| 6 | Users can signup and own their nickname |  |  |  |  |
| 7 | Users can create own "public" rooms |  |  |  |  |
| 8 | Admin can ban users |  |  |  |  |
| 9 | Chats can be persisted in DB |  |  |  |  |
| 10 | Users can create private one-to-one rooms to chat directly with other user of the active chat room.
| 11 | Users can create own "private" rooms |  |  |  |  |
| 12 | Users can directly send an email to communicate their private rooms |  |  |  |  |
| 13 | *(Yo Antonia quiero hablar con personas con las que tenga alguna afinidad)* <br /> NOTE: Proposal: <br />"As a senior user, I want to write messages in a chat room, so that can talk with people with whom I have some affinity." |  |  |  |  |
| 14 | *(Yo Jaume quiero crear una sala de chat atractiva sobre platos típicos y recetas)* <br /> NOTE: Proposal: <br />"As a facilitating user, I want to create attractive chat rooms for senior users, so that they can participate chating in them." |  |  |  |  |
| 15 | NOTE: Proposal: <br />As a facilitating user, I want to write messages in the chat rooms that I have created, so that dynamize the conversations. |  |  |  |  |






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

### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
| 1 | Implement dummy data utils |   | Dani | done  |   |
| 1 | Implement REST API rooms |   | Dani | done  |   |
| 1 | Implement room, user, message database one-to-may relations  |   | Dani | done  |   |
| 1 | Documentation, UML , maintain and enhance sections |   | Dani | done  |   |
| 2 | Implement react app with Stomp.js  |  | Nico | done  |



## Sprint 3 - [2023-11-24]

### Goal

> Plan chat development for senior users along with the figure of a facilitator who creates and supervises the chat rooms.
Product to be funded by the health department. 

### Time Table

|                    |     | Mon | Tue | Wed | Thu | Fri | TOTAL |
|--------------------|-----|----:|----:|----:|----:|----:|------:|
| **Nico Ogno**      | Class dev time <br /> Home dev time|  | <br />  |  | <br /> | <br /> | **h** |
| **Daniel Vázquez** | Class dev time <br /> Home dev time | <br />  |  2h <br /> 1h 30min | 2h <br /> 1h 30min | 2h <br /> 1h 30min |  | **h**  |
| **Dulce Morín** | Class dev time <br /> Home dev time | <br />  |  <br /> | <br /> |  <br />  |  <br /> | **h**  |
| **Sara Villanueva** | Class dev time <br /> Home dev time | <br />  |  <br />  | <br /> |  <br />  |  <br />  | **h**  |
| **TOTAL**          |  |  |  |   |   |   | **h**  |   



### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
| 12,(13,14)    | Analyze new actors |        | Dani |        |          |
| 12,(13,14)    | Design User Rest API |        | Dani |        |          |
| 12,(13,14)    | Document modifications for new user stories |        | Dani |        |          |

## Sprint 4 - [2023-12-01]

### Goal

>**Goal summary**
>
> Goal Description. 


### Time Table

|                    |     | Mon | Tue | Wed | Thu | Fri | TOTAL |
|--------------------|-----|----:|----:|----:|----:|----:|------:|
| **Nico Ogno**      | Class dev time <br /> Home dev time|  | <br />  |  | <br /> | <br /> | **h** |
| **Daniel Vázquez** | Class dev time <br /> Home dev time | <br />  |  2h <br /> 1h 30min | 2h <br /> 1h 30min | 2h <br /> 1h 30min |  | **h**  |
| **Dulce Morín** | Class dev time <br /> Home dev time | <br />  |  <br /> | <br /> |  <br />  |  <br /> | **h**  |
| **Sara Villanueva** | Class dev time <br /> Home dev time | <br />  |  <br />  | <br /> |  <br />  |  <br />  | **h**  |
| **TOTAL**          |  |  |  |   |   |   | **h**  |   



### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
|     |      |        |     |        |          |




## Sprint 5 - [2023-12-01]

### Goal

>**Goal summary**
>
> Goal Description. 


### Time Table

|                    |     | Mon | Tue | Wed | Thu | Fri | TOTAL |
|--------------------|-----|----:|----:|----:|----:|----:|------:|
| **Nico Ogno**      | Class dev time <br /> Home dev time|  | <br />  |  | <br /> | <br /> | **h** |
| **Daniel Vázquez** | Class dev time <br /> Home dev time | <br />  |  2h <br /> 1h 30min | 2h <br /> 1h 30min | 2h <br /> 1h 30min |  | **h**  |
| **Dulce Morín** | Class dev time <br /> Home dev time | <br />  |  <br /> | <br /> |  <br />  |  <br /> | **h**  |
| **Sara Villanueva** | Class dev time <br /> Home dev time | <br />  |  <br />  | <br /> |  <br />  |  <br />  | **h**  |
| **TOTAL**          |  |  |  |   |   |   | **h**  |   



### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
|     |      |        |     |        |          |



## Sprint 6 - [2023-12-08]

### Goal

>**Goal summary**
>
> Goal Description. 


### Time Table

|                    |     | Mon | Tue | Wed | Thu | Fri | TOTAL |
|--------------------|-----|----:|----:|----:|----:|----:|------:|
| **Nico Ogno**      | Class dev time <br /> Home dev time|  | <br />  |  | <br /> | <br /> | **h** |
| **Daniel Vázquez** | Class dev time <br /> Home dev time | <br />  |  2h <br /> 1h 30min | 2h <br /> 1h 30min | 2h <br /> 1h 30min |  | **h**  |
| **Dulce Morín** | Class dev time <br /> Home dev time | <br />  |  <br /> | <br /> |  <br />  |  <br /> | **h**  |
| **Sara Villanueva** | Class dev time <br /> Home dev time | <br />  |  <br />  | <br /> |  <br />  |  <br />  | **h**  |
| **TOTAL**          |  |  |  |   |   |   | **h**  |   



### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
|     |      |        |     |        |          |


## Sprint 7 - [2023-12-15]

### Goal

>**Goal summary**
>
> Goal Description. 


### Time Table

|                    |     | Mon | Tue | Wed | Thu | Fri | TOTAL |
|--------------------|-----|----:|----:|----:|----:|----:|------:|
| **Nico Ogno**      | Class dev time <br /> Home dev time|  | <br />  |  | <br /> | <br /> | **h** |
| **Daniel Vázquez** | Class dev time <br /> Home dev time | <br />  |  2h <br /> 1h 30min | 2h <br /> 1h 30min | 2h <br /> 1h 30min |  | **h**  |
| **Dulce Morín** | Class dev time <br /> Home dev time | <br />  |  <br /> | <br /> |  <br />  |  <br /> | **h**  |
| **Sara Villanueva** | Class dev time <br /> Home dev time | <br />  |  <br />  | <br /> |  <br />  |  <br />  | **h**  |
| **TOTAL**          |  |  |  |   |   |   | **h**  |   



### Tasks

| PBI | Task | Effort | Who | status | Comments |
|-----|------|-------:|-----|--------|----------|
|     |      |        |     |        |          |


