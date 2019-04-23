### 1. Introduction
### i.Purpose of the system
The main purpose of the system is to provide solidarity among students staying in dormitories. This system eliminate the helplessness of the students who have just moved to the dormitories or the students who have been living there for some time. In the Dormitory Student Exchange System, students living in dormitories, especially if they come from outside of the country or from abroad, will be able to lend and borrow items from each other if they need goods(furniture, kitchen staff, electronics etc.). In this way, the students will be able to reach their needs quickly and easily, and they will not have to pay for it.

### ii.Design goals

The aim of our design is to give the residents a safe space where to exchange their utensils and to create a feedback system to enforce the reliability of these interchanges.

### iii.Definitions, acronyms, and abbreviations
Important terms and concepts are listed her
 
System:  Any system is intercepted.
Register:  Students should add to Dormitory Student Exchange System Database to borrow items or add items.
Log in:  Students or dormitory administration to enter the system to perform the work.
Publish item:  Students add items to their pages to lend their belongings to other students.
Borrow item:  Students get the items they need from another student.
Give feedback: Students are notified about each other and their items.
Browse Marketplace: Students look for what they need in the system.
Report Student: Notice students who use badly borrowed items or do not bring them back on time.
Delete profile: Removal of the profiles of students or administrators who leave dorm.
Add a dorm admin:  Assign a new administrator to the specified dorm in the system.
Add a dorm:  Adding a new dorm to the system.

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
The database of our system will contain information specific to each actor, transaction (lending-borrowing an item) as well as to each item available. It will be as follows:<br/>
1.	Central Management Administrator<br/>
●	CMA’s full name<br/>
●	Password<br/>
●	ID number<br/>
●	Email address<br/>

2.	Dorm Administrator<br/>
●	DA’s full name<br/>
●	Password<br/>
●	ID number<br/>
●	ID number of dormitory assigned<br/>
●	Email address<br/>

3.	Student<br/>
●	Full name<br/>
●	Password<br/>
●	ID number<br/>
●	ID number of dormitory assigned<br/>
●	Room number<br/>
●	Arrival date<br/>
●	Departure date<br/>
●	Mean feedback rate<br/>
●	History of transactions<br/>

4.	Registered Transaction<br/>
●	ID of lender<br/>
●	ID of borrower<br/>
●	ID of item<br/>
●	Feedback rating<br/>
●	Comment<br/>
●	Date of Lending<br/>
●	Agreed date of return<br/>
●	Real date of return<br/>

5.	Registered Item<br/>
●	ID of item<br/>
●	Photograph<br/>
●	Name<br/>
●	Description<br/>
●	Number of times lended<br/>
●	ID of lender<br/>
●	Value ( 3 Categories: Expensive, Medium, Cheap )<br/>


### v.Access control and security

Due to the project, the Access Control and Security issue is considered a low-level issue for this project. Only a brief introduction will be given as followed:
A secure access control mechanism that prevents unauthorised or even malicious users from using the network must be incorporated. The access control mechanisms must operate fully transparent to any correspondent node in the network. End users of the access network should, apart from the initial authentication at login time, not notice any changes when using the network 
Network security is a broad topic that can be addressed at the data link, or media, level (where packet snooping and encryption problems can occur), at the network, or protocol, layer (the point at which Internet Protocol (IP) packets and routing updates are controlled), and at the application layer (where, for example, host-level bugs become issues). As a result, IPv6 protocol stacks are required to include IPsec. IPsec allows authentication, encryption, and compression of IP traffic. Except for application-level protocols like SSL or SSH, all IP traffic between two nodes can be handled without adjusting any applications. The benefit of this is that all applications on a machine can benefit from encryption and authentication, and that policies can be set on a per-host  basis, not per application/service.
Due to the limitation of the current working environment, the IPv6 will not be used in the project.


### vi.Global software control

### External control flow (between subsystems) </br>
• Control flow is distributed within the project. This means that there is no central control instance, but each service has its own control flow.  </br>
• Services request input (”needs”), wait for it and resume control when it arrives. There is a dispatcher (”Service Manager”) coordinating communication between processes and balancing needs and abilities between single services.  </br>
### Concurrent control 
• Multithreading The service manager uses threads, so that a large number of services is able to use the service manager simultaneously. The service manager also handles asynchronous events within the system. </br>
### Internal control (within a single process)
 • Every single service uses internal methods to notify the other subsystems of its own status, its needs and abilities. </br>

### vii.Boundary conditions
One of the main proposals of Boundary Conditions is to descibe how the whole system can be started, what services have to be initializes first. Following figures show the system start. First of all, systems, dormitory management system and student system are interdependent, and there will be separate entrances to the two. The dormitory management staff will be able to see but not be able to intervene (eg deleting things, adding items). Students will not have access to other students' pages because they have their own registration pages.

### Administrator Module
![SDD-boundary-condition-1](https://user-images.githubusercontent.com/39214084/56595409-41fdf280-65f7-11e9-9d29-10c29fb7b582.png)</br>

### Student Module
![SDD-boundary-condition-2](https://user-images.githubusercontent.com/39214084/56595526-78d40880-65f7-11e9-85f9-12a7267a49b5.png)

### 4. Subsystem services

We used “coupling” for our subsystems. Our subsystems are strongly coupled, it’s hard to modify one without modifying the other.

![SubsytemArchitecture](https://user-images.githubusercontent.com/34936563/56475983-8757de00-6498-11e9-8326-83b081d5586d.jpg)

### Glossary