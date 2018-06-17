Welcome to the JIRA-plugin wiki!

Advantages:
•	Issue will log automatically
•	Issue tracking\Reporting is easy for client or technicians

-	No action is required to JIRA server configuration

STEPS are as follow:

JIRA plugin – install 
 
Plugin global configuration- 
 

Test project creation 
 
Project configuration – on post build action
 

 




_For Unit test commands: _

curl -D- -u kiran.kurabar:******  -X POST --data-binary "@ksk.json"  -H "Content-Type: application/json" http://localhost:8080/rest/api/2/issue/

http://localhost:8080/rest/api/2/issue/kp-1

_create ksk.json as follows__
***


{
"expand": "renderedFields,names,schema,operations,editmeta,changelog,versionedRepresentations",
"id": "10000",
"self": "http://localhost:8080/rest/api/2/issue/10000",
"key": "KP",
"fields": {
"issuetype": {
"self": "http://localhost:8080/rest/api/2/issuetype/10001",
"id": "10001",
"description": "A task that needs to be done.",
"iconUrl": "http://localhost:8080/secure/viewavatar?size=xsmall&avatarId=10318&avatarType=issuetype",
"name": "Task",
"subtask": true,
"avatarId": 10318
},
"description": "abcdefgh",
"summary": "my love",
"project": {
"self": "http://localhost:8080/rest/api/2/project/10000",
"id": "10000",
"key": "KP",
"name": "kiran project"
}
}
}



