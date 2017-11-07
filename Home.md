# StudyGroup - CSCI 150 Fall 2017 Project
[1. Introduction](#intro)  
[2. Description](#description)  
[3. Requirements](#requirements)  
	&nbsp;&nbsp; [3.1 UI Requirements](#ui-req)    
	&nbsp;&nbsp; [3.2 Functional Requirements](#functional-req)   
	&nbsp;&nbsp; [3.3 Non-Functional Requirements](#nonfunctional-req)  
[4. Prioritization](#prioritization)   
[5. Diagrams](#diagrams)
## <a name="intro"></a>1. Introduction
### 1.1 Purpose
StudyGroup is a desktop application that allows students to study together no matter where they are. This wiki serves as a collection of requirements for the development of this software. These requirements are to aid in the development of the app by providing a proper outline of priorities to be followed during various stages of development.

### 1.2 Scope
StudyGroup is a program by students, for students. Many benefit from cooperative learning. This application looks to fill the gap faced by students that do not have the ability to easily meetup with others for study sessions. StudyGroup provides various functionality for efficient studying over the internet. With students being the primary consumer, the application needs to be freely available for everyone.

Every user first makes an account and connects their StudyGroup client to the server, which is able to host multiple groups at once. These groups are able to study together and use the built-in study tools, such as whiteboard mode and flashcard mode. The server and database must be able to facilitate account creation/login and transmit chat to users within the appropriate group. The client must be able to establish a reliable connection with the server and communicate relevant information when needed.

### 1.3 Overview
This wiki first covers an in-depth description of the aspects of the project's scope. Sections are broken down to better illustrate the purpose and concept behind the application. In the next section specific design, functional, and performance requirements are presented. These requirements are given with dependencies in mind. This section serves as a reference for the developers to follow during development. Finally, a breakdown of feature priorities are given. This provides the expected flow of the development and testing phases.

## <a name="description"></a>2. Description
### 2.1 Product Components  
There are three main components to this product: the client, the server, and the database.  
 ![](https://i.imgur.com/1zCqTWO.png)
  
**2.1.1 The Client**  
The client is the user interactive experience. This is the application that users download and is the direct line of interaction for the user with the rest of the components, including other clients. The client has the role of initiating communication with the server. Since the client's responsibility stems from user interaction, a GUI is an essential component of the client and everything else must be built around it. Furthermore, as the direct line to the user, performance is key. For these reasons Qt C++, a powerful GUI development framework, is chosen to expedite these development needs.

**2.1.2 The Server**  
This component is the intermediary between clients and the database. This software is responsible for processing all requests from all clients, interacting with the database if necessary, and then relaying the relevant communications to the proper clients. The server is always running, listening on a chosen port for incoming TCP data from clients. A popular language for server-side programming, PHP is chosen to fill this role.

The server must be able to keep track of all users currently logged in, all groups created and users currently in each group, and handle implement all the logic required for interaction between clients. The database is instrumental in allowing this to happen.

**2.1.3 The Database**  
The database stores information for accounts, retaining group information, and chats. Chats must be stored so logging in from a different client does not affect the ability of the client to display chat history. This component is interacted with by the server, and instructions are passed through PHP MySQLi functions to it. The database will also store real-time information such as current users in each group, and online users.

Example account storage table:  
  
| Username  | Pass      | Email                        | Status | 
|-----------|-----------|------------------------------|--------|
| Testuser1 | testpass  | example<i></i>@email.com     | Online |
| Usertest2 | pass123   | another<i></i>@example.com   | Offline|

Example group table:  
  
| CreatorName | userList | user | Clock | Message |
|-------------|----------|------|-------|---------|
| iMadeDis | iMadeDis | iMadeDis | 1:46 PM | Welcome everyone! |
| NULL | SecondUser | SecondUser | 1:47 PM | Thanks for inviting. |
| NULL | NULL | iMadeDis | 1:50 PM | Is anyone else coming? |

### 2.2 Users
This application has only one type of user. All users interact only with the client desktop application. The client must provide all the functionality for the user. Some examples of required functionality would be creating accounts, creating new groups, joining groups, and changing account information. These users must be able to also communicate with each other, and therefore client applications must be capable of transferring data through a server to each other.

## <a name="requirements"></a>3. Requirements
### <a name="ui-req"></a>3.1 UI Requirements
Login page, profile page, chat page, study page, etc etc

_ID:_ UIR1  
**Main window:**
> * _Description:_ Given that a user has downloaded and started the program, a window must be displayed to the user.  
> * _Rationale:_ In order for the user to see a UI.
> * _Dependency:_ None.

&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR2  
&nbsp;&nbsp;&nbsp;&nbsp;**Login/Create account page:** 
>> - _Description:_ Given that a main window has opened, the first page displayed by the window should be a page that allows a user to either log in, or to create a new account.  
>> - _Rationale:_ In order for the user to see how to log in or create an account.  
>> - _Dependency:_ UIR1   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR3  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Main page:**  
> >> - _Description:_ Given that a user has logged in, the login/create account page should change into a main page where all other functionality of the program can be held.  
> >> - _Rationale:_ In order for the UI to have space for the main functionality.  
> >> - _Dependency:_ UIR2  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR4  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Group buttons and inputs:**
>> >> - _Description:_ Given that the UI is on the main page, there must be buttons that allow a user to join or create a group that depend on text inputs also available.  
>> >> - _Rationale:_ In order for the UI to support joining and creating groups.  
>> >> - _Dependency:_ UIR3  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR5  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Group widget:**  
> >> >> - _Description:_ Given that a user has joined or created a group, a group widget must open within the main page that facilitates all the group functionality required.  
> >> >> - _Rationale:_ In order for groups to be supported in the UI.  
> >> >> - _Dependency:_ UIR4

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR6  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Group chat:**  
>> >> >> - _Description:_ Given that the group widget is displayed, there must be a chat area with a chat box and text input area.  
>> >> >> - _Rationale:_ In order for chats to be supported in the UI.  
>> >> >> - _Dependency:_ UIR5  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR7  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Users online list:**
>> >> >> - _Description:_ Given that the group widget is displayed, there must be an area where all online users are displayed.  > - _Rationale:_ In order for online users to be seen in the UI.
>> >> >> - _Dependency:_ UIR5  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR8  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Whiteboard:**  
>> >> >> - _Description:_ Given that the group widget is displayed, there must be an area where all users may draw.  
>> >> >> - _Rationale:_ In order for whiteboards to be supported in the UI.
>> >> >> - _Dependency:_ UIR5  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR9  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Flash cards:**
>> >> >> - _Description:_ Given that the group widget is displayed, there must be an area where users may use flashcards.  
>> >> >> - _Rationale:_ In order for flash cards to be supported in the UI.
>> >> >> - _Dependency:_ UIR5  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ UIR10  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Microphone:**  
>> >> >> - _Description:_ Given that the group widget is displayed, there must be a button to activate/deactivate a microphone.  
>> >> >> - _Rationale:_ In order for a microphone to be toggled in the UI.
>> >> >> - _Dependency:_ UIR5

### <a name="functional-req"></a>3.2 Functional Requirements 
_ID:_ FR1  
**Download desktop software** 
> - _Description:_ A user should be able to download the software through either a direct download link or through the group website.  
> - _Rationale:_ In order for a user to download the software  
> - _Dependency:_ None  
  
&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR2  
&nbsp;&nbsp;&nbsp;&nbsp;**User registration** 
>> - _Description:_ Given that a user has downloaded the software, then the user should be able to register through the client. The user must provide username, password, and email address.  
>> - _Rationale:_ In order for a user to register through the client.  
>> - _Dependency:_ FR1  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR3  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**User log-in** 
> >> - _Description:_ Given that a user has registered, then the user should be able to log in to the client. The log in information will be stored in a database and in the future the user will be required to submit their information.  
> >> - _Rationale:_ In order for a user to log in through the client.  
> >> - _Dependency:_ FR2 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR4  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Security questions** 
>> >> - _Description:_ Given that a user has logged in, then the user should be able to pick a security question from a list and submit his/her personal answer.  
>> >> - _Rationale:_ In order for a user to set account security.  
>> >> - _Dependency:_ FR3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR5  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Retrieve password** 
>> >> - _Description:_ Given that a user has set their recovery questions, then the user should be able to retrieve their password or username through the recovery screen.  
>> >> - _Rationale:_ In order for a user to retrieve his/her password.  
>> >> - _Dependency:_ FR4  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR6  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Personal message**  
> >> >> - _Description:_ Given that a user is logged in, the user should be able to send a private message (PM) to another user. Upon submitting a username and message, a separate chat room should open between the two users.  
> >> >> - _Rationale:_ Functionality of private messaging.  
> >> >> - _Dependency:_ FR3  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR7  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Group creation**  
> >> >> - _Description:_ Given that a user is logged in, then the user should be able to create a new group. After submitting the group name, the user should automatically join the group.  
> >> >> - _Rationale:_ In order for a user to create a new group.  
> >> >> - _Dependency:_ FR3 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR8  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Group join** 
>> >> >> - _Description:_ Given that a user is logged in, then the user should be able to access any group by using a password. The groups will by default have a chat room.  
>> >> >> - _Rationale:_ In order for a user to join a group.  
>> >> >> - _Dependency:_ FR7   
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR9  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Chat room**  
>> >> >> - _Description:_ Given that a user is in a group, there should be a scrolling chat room available. A user may type in the chat bar, and upon pressing enter whatever they typed will be stored in a database and become visible to every user in the group.  
>> >> >> - _Rationale:_ Functionality of a group chat room.  
>> >> >> - _Dependency_ FR7  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR10  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Whiteboard**
>> >> >> - _Description:_ There should be an optional additional screen of the group room taken up by a whiteboard. Users of the group can write and draw on the whiteboard at will, where their input will be shown to all members of the group.  
>> >> >> - _Rationale:_ Functionality of whiteboards.  
>> >> >> - _Dependency:_ FR7  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR11  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Flashcards**  
>> >> >> - _Description:_ There should be an optional additional screen of the group room taken up by flashcards. Users of the group should be able to write on either side of multiple cards, and make them available to the rest of the group.  
>> >> >> - _Rationale:_ Functionality of flashcards.  
>> >> >> - _Dependency:_ FR7   
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_ID:_ FR12  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Voice Chat**  
>> >> >> - _Description:_ There should be an option to activate a microphone. Users should be able to both speak and hear others at the same time.  
>> >> >> - _Rationale:_ In order for users to communicate vocally with each other.  
>> >> >> - _Dependency:_ FR7  
  
### <a name="nonfunctional-req"></a>3.3 Non-Functional Requirements
**3.3.1 Responsive UI:**  
> - The wait time between interacting with the User Interface and receiving a response needs to be no more than 5 seconds for any action for a fluid user experience. This requires clean, efficient servers to relay information between the application and the database.  
  
**3.3.2 Network connectivity:**  
> - All networking functions needs to take no longer than 5 seconds and time out if 5 seconds is reached.  
  
**3.3.3 Operating System compatibility:**  
> - The application needs to be able to deploy to both Windows and MacOS.  
  
**3.3.4 Screen Size:**
> - The application needs to be fully usable at a minimum of 800x600 screen size.
  
## <a name="prioritization"></a>4. Prioritization
### 4.1 Timeline by Role

| Week | Back-end Goal | Front-end Goal |
|------|---------|----------------|
| 1-2 | Set up server and database<br />Plan and document back-end functional requirements | Download and setup Qt<br />Plan and document basic UI requirements |
| 3 | Establish client-server connection and basic TCP protocols | Establish client-server connection and basic TCP protocols |
| 4-5 | Login functionality<br />Login testing | Design UI layout<br />Implement login functionality<br />Login requirements testing |
| 6-7 | Plan Group TCP protocols<br />Group creation and joining<br />Group functionality testing | Design Group UI<br />Implement Group creation and joining TCP protocols<br />Group functionality testing |
| 8 | Establish chat and whiteboard TCP protocols | Establish chat, whiteboard, flash-cards TCP protocols |
| 9-10 | Implement chat, whiteboard, flash-cards multi-user functionality | Develop chat-box, whiteboard, and flash-cards UI<br />Implement chat, whiteboard, and flash-cards TCP protocols |
| 11 | Establish voice transmission TCP protocols<br />Implement transmitting voice data | Develop client microphone functionality<br />Implement voice TCP protocols |
| 12 | Server/Database test-cases<br />Testing and debugging | UI test-cases<br />Testing and debugging<br />Design revisions |
| 13 | Testing and debugging | Testing and debugging |

## <a name="diagrams"></a>5. Diagrams
### <a name="activity"></a>5.1 Activity Diagram
As groups are the central part of this application, here is an activity diagram of the group processing part
 ![](https://raw.githubusercontent.com/ParkerD559/UMLdiagrams/master/StudyGroupActivity.png)
