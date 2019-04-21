 ## 1.Introduction
### i.          Purpose of the system
The main purpose of the system is to provide solidarity among students staying in dormitories. This system eliminate the helplessness of the students who have just moved to the dormitories or the students who have been living there for some time. In the Dormitory Student Exchange System, students living in dormitories, especially if they come from outside of the country or from abroad, will be able to lend and borrow items from each other if they need goods(furniture, kitchen staff, electronics etc.). In this way, the students will be able to reach their needs quickly and easily, and they will not have to pay for it.
### ii.          Scope of the system
In the Dormitory Student Exchange System, students can borrow the items they need from each other and return the items borrowed within the specified period. Students can score items borrowed and give feedback about each other.
There are 3 types of users in the Student Exchange System: Dorm administration, Central Management Administration. Dorm administration can add or delete students to the system based on feedback. Central Management Administration chooses Dorm administrations to manage the dormitories.
 
### iii.          Objectives and success criteria of the project
 
The success of the application depends on the achievement of the following key objectives:
 
• Good design of the database.
• The use of automatic test cases.
• Easy to access.
 
### iv.          Definitions, acronyms, and abbreviations
 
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
 
###  v.          References

### vi.          Overview

## 2.Current system

There is no new system, but current state of affairs for our project is as follows:
There is a web page in our current system. This web page is designed for students staying in a dormitory. This web page is like a platform to meet with students who want to lend their belongings to students who are staying in dormitories when they need items. Students who want to give items, can enter the system and publish the items. Students who are in need of goods can access the system and firstly they can browse the market. Then they can borrow.In fact, they do not have any difficulty in making this choice by making a selection of feedback. Another current situation is the management of this system.Responsible for student accounts and operations is that Dorm Administration.Also, the person responsible for  Dorm Administration is Central Management Administration.


## 3.Proposed system

###  i.Overview

 In this section we will explain our system in terms of function.

### ii.Functional requirements

 Student has to be logged in to system.
 Student has able to look at the marketplace for the things that can be traded.
 Student can borrow or lend something from other students with some rules.
 After change user is able to give an evaluation of this change’s quality.
 Administration will be able to see the reputations of students. The reputation is automatically updated.
 Students who have more than limit of bad reputation are going to be banned.
 Central Management Administration is able to create a Dorm Administrator’s account.
 Central Management Administration is able to update a Dorm Administrator’s account.
 Central Management Administration is able to delete a Dorm Administrator’s account.
 The dorm administration can see student's situation for item and education.



###  iii.Non functional requirements

### a.Usability

 Students must be registered in the system.
 They should only be able to access the system to use the system.
 Dormitory information must be registered in the system and the student should not make any changes.
 Through voting, the students will be able to evaluate more easily to get things.
 Students who violate any rights in the system, the dormitory management will be able to intervene.


### b.Reliability

 The codes in the project will be checked as the stages are completed. Any code can be easily intercepted in case of 
 insertion and removal.
 As the project is completed, the project will be tested manually and the code will be enhanced to improve functionality.


### c.Performance

 Students will be able to borrow items safely and easily.
 Voting will be able to easily decide which items to borrow.


### d.Supportability

 Since it will be a web application, it will be easily accessible on the web without needing any environment (application download etc.).

### e.Implementation

 Project will be implemented in C#.
 Project graphical user interfaces will be created using a JAVA GUI editor.

### f.Interface

 Student information and the dormitory information of the student will be registered in the system.


### g.Packaging

 The dormitory manager and students will have access to the system.
 Since the system will be available on the web, no download will be required.

### h.Legal

### iv.System models

### a.Scenarios

![Scenarios](https://user-images.githubusercontent.com/39214084/55751491-734ebe00-5a4e-11e9-8329-df31bebee185.png)

### b.Use Case Model

![Use case model-1](https://user-images.githubusercontent.com/39214084/55751677-f243f680-5a4e-11e9-938a-2c58925aa9f5.png)

![Use case model-2](https://user-images.githubusercontent.com/39214084/55751820-47800800-5a4f-11e9-9840-4105ba696c9a.png)

![Use case model-3](https://user-images.githubusercontent.com/39214084/55751950-87df8600-5a4f-11e9-8fca-26bb00cf0cf7.png)

![Use case model-4](https://user-images.githubusercontent.com/39214084/55751966-94fc7500-5a4f-11e9-81fe-8344d12431ce.png)

![Use case model-5](https://user-images.githubusercontent.com/39214084/55751984-a34a9100-5a4f-11e9-8d45-583b76aba481.png)

![Use case model-6](https://user-images.githubusercontent.com/39214084/55752023-b4939d80-5a4f-11e9-8c71-aa47e6d32597.png)

![Use case model-7](https://user-images.githubusercontent.com/39214084/55752073-d1c86c00-5a4f-11e9-896a-cfe0592d58f0.png)

![Use case-8](https://user-images.githubusercontent.com/39214084/55752111-e6a4ff80-5a4f-11e9-8969-367df2be6941.png)

![Use case-9](https://user-images.githubusercontent.com/39214084/55752137-f3c1ee80-5a4f-11e9-846f-e9aacd02752c.png)

### c.Object Model

![Object Model](https://user-images.githubusercontent.com/39214084/55752198-18b66180-5a50-11e9-97b6-a1e9b6e1760b.png)

● ​Dorm Admin. - Dorm: ​It is a 1-1 relation because one dorm administrator can only be assigned to a single dorm, and viceversa. No multiple administrators.<br/>
● ​Dorm - Student​: It is a 1 to many relationship because a student can only be assigned to one dorm, but a dorm obviously contains a lot of students.<br/>
● ​Student - Report:<br/> 
&nbsp;&nbsp;&nbsp;○ Reporter:​ 1-many because a student can file many reports, but these reports will be filed only by one student.<br/> 
&nbsp;&nbsp;&nbsp;○ Reported: ​1-1 because you only can report one student at a time.<br/> 
● ​Transaction - Report:​ 1-1 because a transaction can only have one report and a report can only be about one transaction.<br/> 
● ​Student - Transaction: ​1 to many because a student can take part in many transactions, but a transaction can only be carried out by one student.<br/> 
● ​Student - Item:​ 1 to many because a student can own many items, which on the other side, con only have one owner.<br/> 
● ​Item - Transaction:​ 1 to many because each transaction will only ocur with one item but an item can have many transactions associated.<br/> 
● ​Feedback - Transaction​: 1-1 because you can only give feedback once for a single transaction.<br/> 

### d.Dynamic Model
 Our models for systems architecture are based on UML. We used user password and ID informations. 

![Dynamic Model-1](https://user-images.githubusercontent.com/39214084/55752285-43a0b580-5a50-11e9-8cb1-c91b8964c0c4.png)

 We used “coupling” for our subsystems. Our subsystems are strongly coupled, it’s hard to modify one without modifying the other.

![Dynamic Model-2](https://user-images.githubusercontent.com/39214084/55752324-5915df80-5a50-11e9-982c-862e46ee4eb8.png)

### e. User interface—navigational paths and screen mock-ups

### Project of the interface

![Interface-1](https://user-images.githubusercontent.com/39214084/55752358-6fbc3680-5a50-11e9-92f6-709d00ad2607.png)

### Figure-1

 In figure 1, administrator open sample page after login the system. Administrator can
able to add student, add dorm, delete student, delete admin or look reports from their
opening page.

![Interface-2](https://user-images.githubusercontent.com/39214084/55752383-86fb2400-5a50-11e9-8cd9-870cb3b442e8.png)

### Figure-2

In figure 2, student sample borrowing interface is showing. After search the item from
search page, student can see the information that can be entered from lender.
Students can also see the user information from that page.

![Interface-3](https://user-images.githubusercontent.com/39214084/55752406-97130380-5a50-11e9-8d4b-6ed7087b132c.png)

### Figure-3

In figure 3, when students want to lend an item, they have to upload an image and
enter some information about entered item.

