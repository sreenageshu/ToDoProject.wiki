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

SQL> create table 