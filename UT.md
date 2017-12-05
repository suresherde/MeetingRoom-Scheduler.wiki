1/ Add Rooms:
http://localhost:7001/rest/db/room/addRoom

{
	"roomName":"Chatreuse",
	"roomStatusId":1
}

2/ Add Schedule:
http://localhost:7001//rest/db/room/addScheduler
  {
        
        "roomSchedulerStartDtg": "2017-11-28T15:30:00.000+0000",
        "roomSchedulerEndDtg": "2017-11-28T16:30:00.000+0000",
        "loginId": 451,
        "subject": "meeting 1",
        "rooms": {
            "roomId": 2
        }
    }

3/ Get Schedule by Date
http://localhost:7001/rest/db/room/getScheduleByStartDate/2017-11-28

4/ Get All room
http://localhost:7001/rest/db/room/getAllRoom

5/ Update schedule
http://localhost:7001/rest/db/room/updateScheduler
{
        "roomSchedulerId": 1,
        "roomSchedulerStartDtg": "2017-11-28T16:30:00.000+0000",
        "roomSchedulerEndDtg": "2017-11-28T17:30:00.000+0000",
        "loginId": 451,
        "subject": "meeting 1",
        "rooms": {
            "roomId": 2,
            "roomName": "Chatreuse",
            "roomStatusId": 1
        }
    }
6/ get schedule: start date and time
http://localhost:7001/rest/db/room/getScheduleByStartEndTime
 {
       
    "roomSchedulerStartDtg":"2017-11-28T15:30:00",
    "roomSchedulerEndDtg": "2017-11-28T16:30:00",
    "loginId": "451"
    
 }

7/ Database: CREATE DATABASE room_scheduler;

8/ Add Login
http://localhost:7002//rest/db/login/addLogin

{
       
       "loginFName": "Shoaib",
        "loginLName": "shan",
        "loginName": "skhan@gmail.com",
        "loginPassword": "password!1",
        "loginEmail": "skhan@gmail.com",
        "loginPhoneNo": null
    }

9/ Getall login
http://localhost:7002//rest/db/login/getAllLogin

10/ getLoginByName - validation will be performed
{
	"loginName": "suresh@gmail.com",
     "loginPassword": "password!1"
}
11/After registering to eureka service, call to add login
http://localhost:7003/api/user-mgt-service/rest/db/login/addLogin
{

   "loginFName": "Shoaib",
    "loginLName": "shan",
    "loginName": "skhan@gmail.com",
    "loginPassword": "password!1",
    "loginEmail": "skhan@gmail.com",
    "loginPhoneNo": null
}

12/ to retrive room list, after the success login:
http://localhost:7003/api/user-mgt-service/rest/db/login/getLoginByName
{
    "loginName": "skhan@gmail.com",
    "loginPassword": "password!1"
}
