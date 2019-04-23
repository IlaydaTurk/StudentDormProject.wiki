
# Dormitory Student Exchange System

##  Team Members:
Nihan Nur AYDIN, İlayda Selin TÜRK, Merve KARAKAYA  

## Table of Contents:
[● Vision Statement](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#vision-statement)<br/>
[● Feature List](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#feature-list)<br/>
[● Domain Analysis](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Design#domain-analysishttps://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#domain-analysis)<br/>
[● UML Use Case Diagram](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#uml-use-case-diagram)<br/>
[● UI Sketches](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#ui-sketches)<br/>
[● Key Use Cases](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#key-use-cases)<br/>
[ &nbsp;&nbsp;&nbsp;    ○ Student](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#student-)<br/>
[ &nbsp;&nbsp;&nbsp;   ○ Dorm administration](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#dorm-administration-)<br/>
[ &nbsp;&nbsp;&nbsp;    ○ Central Management Administration](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#central-management-administration-)<br/>
[● UML Class Design](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#uml-class-diagram)<br/>
[● Architecture](https://github.com/IlaydaTurk/ceng396-software-engineering/wiki/Iteration-2:-Design#architecture)
## Vision Statement:

Dormitory Student Exchange System is a web application that helps students who are moved to dormitories. With this project, we want to eliminate the helplessness of the students who have just moved to the dormitories or the students who have been living there for some time. In the Dormitory Student Exchange System, students living in dormitories, especially if they come from outside of the country or from abroad, will be able to lend and borrow items from each other if they need goods(furniture, kitchen staff, electronics etc.). Thus, the presence of better-equipped students who would like to share their belongings with other people would be a solution to our problem. In this way, the students will be able to reach their needs quickly and easily, and they will not have to pay for it. As a result, our web application will meet the students who need and want to help each other and will be the solution to their problems. As a result, our web application will meet the students who need and want to help each other and will try to help them according to their chosen needs.

## Feature List:

The main purpose of our project is that students can easily share their items with each other when they need for students staying in dormitories. The dormitory information in our system will be taken from the school system. We will make a page for the student. Students will register on this page. The student who needs the item will fill the goods, dormitory information and contact details. The student who will give the item will be able to communicate with the student in need. (optional) The student who needs the item, how long it needs to add to the system. (optional) The category selection section can be made for the items to be borrowed.

The main purpose of our project is to enable students to share their items easily when they need them. The dormitory information in our system will be taken from the school system. School management, dormitory, user can be deleted. We'll make a page for the student. Students will register on this page. Students who need the item will fill in their dormitory information and contact details. The student who will give the item will be able to communicate with the student in need. Students will be able to vote on each other's pages about the items they borrowed and lent and the use of items. The student who uses the item badly can be prevented in the system. 
(optional) The student who needs the item, how much time to add to the system. (optional) The category selection section can be made for items to be borrowed.

## Domain Analysis:

When designing this application, we are focused on students who stay in dormitories especially new students who are move into the dormitories. New students may need many things and they can not have enough money for buy them or they can not find needed things or they can not have time for buying them when they are get used to their new dormitory life and their new student life. And for former students staying dormitory may need many things too. They can have got it but maybe it corrupted or broken. So they may need this thing emergency. The existence of better-equipped students willing to share their belongings with other people is a solution to this, but the difficulties of communication between residents blocks this solution. Our app will provide this communication between students. In the app Administrators control students, behavior's complied rules and they provide items changing between dormitories too.

## UML Use Case Diagram
![Uml Use Case Diagram](https://user-images.githubusercontent.com/34936563/54456821-d2335700-4770-11e9-9a63-6f4ad504f175.png)

## UI Sketches
![UI_SKETCH](https://user-images.githubusercontent.com/34936563/54456957-29392c00-4771-11e9-91d7-6cdc41a1f253.jpg)
## Key Use Cases

### Student :
● Student has to be logged in to the system. Administration is responsible for the accounts. They give the student his/her password and ID number.<br/>
● The student will specify his/her need and make a choice among actions.<br/>
● Student is able to look at the marketplace for the things that can be traded.<br/>
● Student can borrow or lend something from other students with some rules.<br/>
● There will be a certain time for a change or specified things to change and safety of the thing that will be changed is very important and the main subject of evaluations.<br/>
● After this change user is able to give an evaluation of this change’s quality.<br/>
● Administration will be able to see the reputations of students. The reputation is automatically updated.<br/>
● Evaluations are going to be effective in future trades that user is going to do.<br/>
● Students who have more than limit of bad reputation are going to be banned.

### Dorm administration :
● The dorm administration takes care of the student's reports.<br/>
● Admins can ask some security questions to students while logging in. There must be
only dormitory occupants in the system.

### Central Management Administration :
● Central Management Administration is able to create a Dorm Administrator’s account.<br/>
● Central Management Administration is able to update a Dorm Administrator’s account.<br/>
● Central Management Administration is able to delete a Dorm Administrator’s account.<br/>

## UML Class Diagram:
![Ekran Görüntüsü (1463)](https://user-images.githubusercontent.com/39214084/55027778-219e4080-5017-11e9-85cb-9db526d79b8f.png)


## Architecture:

We will do a web application. We will develop this application with c # and we will extract the data using MS SQL.
We will develop our application using entity framework.

### Backend:
    ●C#

### Frontend:
    ●Javascript
    ●HTML

### Database:
    ●MS SQL