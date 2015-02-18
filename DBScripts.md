# Oracle

***


[SQL> connect system/OpenText123$]
Connected.
cmd> connect scott/tiger123$
Connected.
SQL> create table Users (UserID varchar2(20) primary key,
  2  DisplayName varchar2(20), email varchar2(20));

Table created.

SQL> create table accounts(UserID varchar(20) references Users(UserID));

Table created.


TaskMain

TaskID
TaskTitle
StartDate
ExpectedEndDate
ActualEndDate
Priority
ExpectedTotalBudget
ActualBudget 
TaskList
TaskListID
(fk)TaskID
Task description
Status (open/inprogress/closed)
SpentAmount
> 
SQL> create table TaskMain(
TaskID                     number primary key,
TaskTitle                  varchar2(50) not null,
StartDate                  Date default sysdate,
ExpectedEndDate            Date,
ActualEndDate              Date
Priority                   number check in (1,2,3,4,5),
ExpectedTotalBudget       number(12,2),
ActualBudget              number(12,2)
);


 Create Table TaskList(
 TaskListID number primary key,
 TaskID  number references TaskMain(TaskID),
 Taskdescription varchar2(40) not null,
 TaskDate     date default sysdate,
 Status  varchar2(20),
 SpentAmount number(12,2)
 )

insert into taskmain values(&taskid,
'&title', sysdate, sysdate, sysdate, 1, null, null);

insert into tasklist values(
&listid,
&taskid,
'dummy description',
sysdate,
'completed',
1000);
> 