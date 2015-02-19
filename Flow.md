a list users

Users table (details of user)
Account		username	password

login-->TASKs Page (save)
		Task List	(save)
		Logout

***
		Think of the Rest Architecture i.e. how will be the path
ex:               
return json
http://10.96.34.153:7777/todo/api/users/{userid}  to get singleuser
                             api/users  to get all users
api/tasks/{taskid}  to get single taskmain
api/tasks   to get all maintasks

api/tasks/{taskid}/tasklist/{tasklistid}  only one task which has given taslistid for that taskid 
api/tasks/{taskid}/tasklist                   all subtasks

You will get User class
