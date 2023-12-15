

Welcome to the **Chat project** wiki!

# Project Summary

The purpose of this project is the creation of a chat system specialized in seniors users. 

The system is distributed in three main components:

- A SPA (Single-page application) based on **React** that runs the chat environment and is consumed by users through a web browser.
- An administration website, which uses **Thymeleaf** for its rendering and whose purpose is the maintenance and management of the rooms and users of the chat system through **CRUD** operations.
- A **Spring Boot** application that serves both, the **React** application clients by synchronizing chats and other necessary functionalities, and the administration website in **Thymeleaf** for operations functionality **CRUD** and its data persistence.

The communications of the chat functionality between the **React** client application and the **Spring Boot** server application are performed using **WebSockets**. While other data provision, such as the rooms predefined by the system, are delivered through a **REST API**. The administration website in **Thymeleaf** is implemented within the **Spring Boot** application that renders the pages based on **HTTP request/response** cycles.

# Repositories

## Spring Boot Server Application. Thymeleaf Admin Website.

[https://github.com/daniel-training/chat-cifo-java-2023](https://github.com/daniel-training/chat-cifo-java-2023)



## React Application

[https://github.com/NicoOgno/chat_client_React_StompJs](https://github.com/NicoOgno/chat_client_React_StompJs)


## Documentation

[https://github.com/daniel-training/chat-cifo-java-2023/wiki](https://github.com/daniel-training/chat-cifo-java-2023/wiki)



# System definition

[System definition](https://github.com/daniel-training/chat-cifo-java-2023/wiki/System-definition)



# Project

[Project](https://github.com/daniel-training/chat-cifo-java-2023/wiki/Project)
[Scrum Team Board](https://miro.com/app/board/uXjVNNeLeOM=/?share_link_id=548035955207)







