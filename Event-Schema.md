### Type of events: 
    1. START
    2. ASSESS
    3. END

**Event Envelope**
```javascript

{
	"eid": String,
	"ets": Long,
	"did": String,
	"userId": String,
	"userType": String, // STUDENT/TEACHER/PARENT
	"stallId": String, //Stall name - CLASSROOM, STAFFROOM, HOME
	"classroomId": String, // Present only if stallId=CLASSROOM
	"edata": EDATA
}
```

## EDATA

**START** 
```javascript
{
    "type": String, //app,portal,staffroom,classroom
    "mode": String //play/edit
}
```
Sample:
```javascript
{
  "eid": "START",
  "ets": 1547613077259,
  "did": "8ceeb01fd99a6c2723d67aaa649190ba",
  "userId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
  "userType": "STUDENT",
  "stallId": "CLASSROOM",
  "classroomId": "grade1",
  "edata": {
    "type": "classroom",
    "mode": "play"
  }
}
```

**END**
```javascript
{
    "progress": Int, // progress percentage
    "duration": Int // Timespent on session
}
```
Sample:
```javascript
{
  "eid": "END",
  "ets": 1547613077259,
  "did": "8ceeb01fd99a6c2723d67aaa649190ba",
  "userId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
  "userType": "STUDENT",
  "stallId": "CLASSROOM",
  "classroomId": "grade1",
  "edata": {
    "progress": 100,
    "duration": 1354
  }
}
```

**ASSESS**
```javascript
{
    "objectId": String, // Content Id
    "subject": String, // 
    "itemId": String, // Assessment id
    "pass": String, // yes/no
    "duration": Int, // TimeSpent on item
}
```
Sample:
```javascript
{
  "eid": "ASSESS",
  "ets": 1547613077259,
  "did": "8ceeb01fd99a6c2723d67aaa649190ba",
  "userId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
  "userType": "STUDENT",
  "stallId": "CLASSROOM",
  "classroomId": "grade1",
  "edata": {
    "objectId": "do_53487589875983478",
    "subject": "maths",
    "itemId": "item_34758349759743854",
    "pass": "yes",
    "duration": 60
  }
}
```

**STAFFROOM WORKFLOW**
```javascript
	START - type = app/portal
		-
		-
		START - type = staffroom
		-
		-
		END - type = staffroom
	-
	-
	END - type = app/portal
```

**CLASSROOM WORKFLOW**
```javascript
	START - type = app/portal
		-
		-
		START - type = classroom
		-
		ASSESS
		ASSESS
		-
		END - type = classroom
	-
	-
	END - type = app/portal
```