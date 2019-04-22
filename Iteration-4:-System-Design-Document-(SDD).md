### 1. Introduction
### i.Purpose of the system

### ii.Design goals

The aim of our design is to give the residents a safe space where to exchange their utensils and to create a feedback system to enforce the reliability of these interchanges.

### iii.Definitions, acronyms, and abbreviations
### iv.References
### v.Overview
### 2. Current software architecture

We will do a web application in our project so we are planning to make our software architecture with client server architecture style because this architecture is divided into three components: Client, server and communication network. Client-Server is the processing model of information. The loop starts when the client sends a request to the server. The server is obliged to respond to the request from the client.That is, a very suitable architecture for a web application.For example, in our web system, we want to login to the system using web browser. In this case, the client sends our request to the server application. The server requests our knowledge by communicating with the database server to see if we are a member. The database processes in the server and sends the result to the server. If our information matches, we will be logged into the system.In our project,we will extract data using MySQL.Also we will develop our application using the entity framework.

This is the example of a UML deployment diagram for this architecture:
![deployment-diagram](https://user-images.githubusercontent.com/48772940/56475571-ad7a7f80-6492-11e9-8a48-1b3f7af1890e.jpg)




### 3. Proposed software architecture
### i.Overview

This section describes project's software architecture and relationship between the subsystems.

### ii.Subsystem decomposition

![SystemArchitecture](https://user-images.githubusercontent.com/34936563/56475981-67c0b580-6498-11e9-8b85-42413297e8e7.jpg)

The subsystems resulting from the subsystem decomposition are:<br/>
• Login Page<br/>
provides the enterence to the system.<br/>
 •New Information<br/>
provides change/update informations<br/>
•User Authentication<br/>
provides user account check.<br/>
•User Table<br/>
provides holding users's data.<br/>
•Exchange Area<br/>
provides borrow/lend items between students.<br/>

### iii.Hardware/software mapping

Web  Based  Dorm Exchange System enables  to  hold dorms, students and students's items  information with datasets. And  provide operation between these datasets . Since Dorm Exchange System runs on top of the Internet, it uses World Wide  Web  technology. And it uses mysql to create database.  To  develop a Dorm Exchange System a  browser on  the client  side, secured web  server that  interacts with  the browser and the data will be integrated.  
![Hardware-Software Mapping](https://user-images.githubusercontent.com/34936563/56475401-76a36a00-6490-11e9-9182-c3fe48668ebc.png)

### iv.Persistent data management
The database of our system will contain information specific to each actor, transaction (lending-borrowing an item) as well as to each item available. It will be as follows:
1.	Central Management Administrator
●	CMA’s full name
●	Password
●	ID number
●	Email address

2.	Dorm Administrator
●	DA’s full name
●	Password
●	ID number
●	ID number of dormitory assigned
●	Email address

3.	Student
●	Full name
●	Password
●	ID number
●	ID number of dormitory assigned
●	Room number
●	Arrival date
●	Departure date
●	Mean feedback rate
●	History of transactions

4.	Registered Transaction
●	ID of lender
●	ID of borrower
●	ID of item
●	Feedback rating
●	Comment
●	Date of Lending
●	Agreed date of return
●	Real date of return

5.	Registered Item
●	ID of item
●	Photograph
●	Name
●	Description
●	Number of times lended
●	ID of lender
●	Value ( 3 Categories: Expensive, Medium, Cheap )


### v.Access control and security
### vi.Global software control
### vii.Boundary conditions
### 4. Subsystem services

We used “coupling” for our subsystems. Our subsystems are strongly coupled, it’s hard to modify one without modifying the other.

![SubsytemArchitecture](https://user-images.githubusercontent.com/34936563/56475983-8757de00-6498-11e9-8326-83b081d5586d.jpg)

### Glossary