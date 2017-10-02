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
There are three main components to this product: the client, the server, and the database.  
 ![](https://i.imgur.com/1zCqTWO.png)
  
**2.1.1 The Client**  
The client is the user interactive experience. This is the application that users download and is the direct line of interaction for the user with the rest of the components, including other clients. The client has the role of initiating communication with the server. Since the client's responsibility stems from user interaction, a GUI is an essential component of the client and everything else must be built around it. Furthermore, as the direct line to the user, performance is key. For these reasons Qt C++, a powerful GUI development framework, is chosen to expedite these development needs.

**2.1.2 The Server**  
This component is the intermediary between clients and the database. This software is responsible for processing all requests from all clients, interacting with the database if necessary, and then relaying the relevant communications to the proper clients. The server is always running, listening on a chosen port for incoming TCP packets from clients. A popular language for server-side programming, PHP is chosen to fill this role.

**2.1.3 The Database**  
The database stores information for accounts, retaining group information, and chats. This component is interacted with by the server, and instructions are passed through PHP MySQLi functions to it.

## 3. Requirements
### 3.1 UI Requirements
Login page, profile page, chat page, study page, etc etc  
**3.1.1 Login/Create Account Page:**  
> - First page of window to be displayed to the user.
> - Must contain appropriate UI to login and create accounts.

**3.1.2 Friends List:**  
> - Must be an area of UI dedicated to displaying user's friend's list.
> - DEPENDENT ON: 3.1.1

**3.1.3 Home Page:**  
> - Area with list of joined groups.
> - Buttons to create or join groups.
> - Welcome/Get Started Tab.
> - DEPENDENT ON: 3.1.1

**3.1.4 Groups Tab:**
> - Display list of groups returned from server
> - DEPENDENT ON: 3.1.3

**3.1.4 Whiteboard Study Area:**  
> - An area of UI must be able to be drawn in by every user in group.
> - DEPENDENT ON: 3.1.3

### 3.2 Functional Requirements 
_ID:_ FR1  
**Download desktop software** 
> - _Description:_ A user should be able to download the software through either a direct download link or through the group website.  
> - _Rationale:_ In order for a user to download the software  
> - _Dependencies:__ None  
  
_ID:_ FR2  
**User registration** 
> - _Description:_ Given that a user has downloaded the software, then the user should be able to register through the client. The user must provide username, password, and email address.  
> - _Rationale:_ In order for a user to register through the client.  
> - _Dependencies:_ FR1  

_ID:_ FR3  
**User log-in** 
> - _Description:_ Given that a user has registered, then the user should be able to log in to the client. The log in information will be stored in a database and in the future the user will be required to submit their information.  
> - _Rationale:_ In order for a user to register through the client.  
> - _Dependencies:_ FR2 

_ID:_ FR4  
**Retrieve password** 
> - _Description:_ Given that a user has registered, then the user should be able to retrieve their password by email.  
> - _Rationale:_ In order for a user to retrieve his/her password.  
> - _Dependencies:_ FR2  
  
_ID:_ FR5  
**Group join** 
> - _Description:_ Given that a user is logged in, then the user should be able to access any group by using a password. The groups will by default have a chat room.  
> - _Rationale:_ In order for a user to join a group.  
> - _Dependencies: FR3  
  
## Still doing these?
ID: FR7  
TITLE: Public groups  
DESC: A user should be able to join any group listed under 'public' from the main page of the client by left clicking on the groups name.  
RAT: In order for a user to join a public group.  
DEP: FR6  

ID: FR8  
TITLE: Private groups  
DESC: A user should be able to join a private group, listed underneath public groups, by left clicking on the group name and entering the password for that group.  
RAT: In order for a user to join a private group  
DEP: FR6  
  
ID: FR9  
TITLE: Searching for a group  
DESC: There should be a search bar on the starting client page a user can interact with. By entering a username or a keyword, the user should be able to limit the list of groups as they desire.  
RAT: In order for a user to search for a group.  
DEP: FR6  
  
ID: FR10  
TITLE: Chatroom  
DESC: There should be a scrolling chatroom available to each individual group. A user may type in the chatbar, and upon pressing enter whatever they typed will be stored in a database and become visible to every user in the group.  
RAT: Functionality of a group chatroom.  
DEP: FR6  
  
ID: FR11  
TITLE: Personal Message  
DESC: A user should be able to message another user individually. Upon sending a private message (PM), a separate chatroom should open between the two users.  
RAT: Functionality of private messaging.  
DEP: FR4  
  
ID: FR12  
TITLE: Whiteboard  
DESC: There should be an optional additional screen of the group room taken up by a whiteboard. Users of the group can write and draw on the whiteboard at will, where their input will be shown to all members of the group.  
RAT: Functionality of whiteboards.  
DEP: FR6  
  
ID: FR13  
TITLE: Flashcards  
DESC: There should be an optional additional screen of the group room taken up by flashcards. Users of the group should be able to  write on either side of multiple cards, and make them available to the rest of the group.  
RAT: Functionality of flashcards.  
DEP: FR6  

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
