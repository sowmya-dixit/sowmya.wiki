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
**END**
```javascript
{
    "progress": Int, // progress percentage
    "duration": Int // Timespent on session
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