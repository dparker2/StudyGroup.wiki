# StudyGroup - CSCI 150 Fall 2017 Project
## 1. Introduction
### 1.1 Purpose
StudyGroup is a desktop application that allows students to study together no matter where they are. This wiki serves as a collection of requirements for the development of this software. These requirements are to aid in the development of the app by providing a proper outline of priorities to be followed during various stages of development.

### 1.2 Scope
StudyGroup is a program by students, for students. Many benefit from cooperative learning. This application looks to fill the gap faced by students that do not have the ability to easily meetup with others for study sessions. StudyGroup provides various functionality for efficient studying over the internet. With students being the primary consumer, the application needs to be freely available for everyone.

Every user first makes an account and connects their StudyGroup client to the server, which is able to host multiple groups at once. These groups are able to study together and use the built-in study tools, such as whiteboard mode and flashcard mode. The server and database must be able to facilitate account creation/login and transmit chat to users within the appropriate group. The client must be able to establish a reliable connection with the server and communicate relevant information when needed.

### 1.3 Overview
This wiki first covers an in-depth description of the aspects of the project's scope. Sections are broken down to better illustrate the purpose and concept behind the application. In the next section specific design, functional, and performance requirements are presented. These requirements are given with dependencies in mind. This section serves as a reference for the developers to follow during development. Finally, a breakdown of feature priorities are given. This provides the expected flow of the development and testing phases.

## 2. Description
### 2.1 Product Components  
There are three main components to this product: the client, the server, and the database. ![](https://i.imgur.com/1zCqTWO.png)

## 3. Requirements
### 3.1 UI Requirements
Login page, profile page, chat page, study page, etc etc  
**3.1.1 Login/Create Account Page:**  
> - First page of window to be displayed to the user.
> - Must contain appropriate UI to login and create accounts.

**3.1.2 Friends List:**  
> - Must be an area of UI dedicated to displaying user's friend's list.
> - DEPENDENT ON: 3.1.1

**3.1.3 Group Page:**  
> - Must display all users present in group.
> - Some way to select a study mode.

**3.1.4 Whiteboard Study Area:**  
> - An area of UI must be able to be drawn in by every user in group.
> - DEPENDENT ON: 3.1.3

### 3.2 Functional Requirements 
**3.2.1 Server Client Connection:**  
> - Server must be able receive client communications.
> - Server must be able to send replies.  

**3.2.2 Server Database Commands:**
> - Server must be able to use MYSQL to check database contents.
> - Server must be able to insert/delete into/from database.  

**3.2.3 Account Creation/Login:**  
> - User must be able to use UI to create accounts.  
> - User must also be able to use UI to login.  
> - DEPENDENT ON: 3.2.1 & 3.2.2  

**3.2.4 Group Creation:**
> - Server must be able to put people into groups and support chat in group.
> - Database must be able to 

**3.2.2 Peer-To-Peer Chatting:**  
> - Students will be able to chat with other students  
> - Chats will be saved for the ability to reference back.  

**3.2.3 Group Chatting:**  
> - Students will also be able to chat within a group while using the provided study tools.  
> - Group chats will also be saved for the ability to reference back.  

**3.2.4 Flash cards:**  
> - Students will be able to create sets of flash cards in order to test knowledge.  

**3.2.5 White boards:** 
> - Students will be able to use a white board in order to provide real time examples and solutions  

### 3.3 Performance Requirements
**3.3.1 Be fast:**  
> - An example of a performance thing.  
> - Idk what to put here.  

## 4. Prioritization
### 4.1 Priority by Role
Idk maybe like a table or something


**Stretch Goals**  
  -Voice  
  -Video  
  -Friends list  
  -A working program  
  -Good grades  
  -Sleep  
