## Event Envelope
```javascript

{
    "eid": String,
    "ets": Long,
    "did": String,
    "visitorId": String, // Visitor Id
    "profileId": String,
    "profileType": String, // STUDENT/TEACHER/PARENT
    "stallId": String, //Stall name - CLASSROOM, STAFFROOM, HOME
    "classroomId": String, // Present only if stallId=CLASSROOM
    "objectId": String, // Content Id
    "edata": EDATA
}
```

### EDATA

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
    "visitorId": "visitor-1",
    "profileId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
    "profileType": "STUDENT",
    "stallId": "CLASSROOM",
    "classroomId": "grade1",
    "objectId": "do_53487589875983478",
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
    "type": String, //app,portal,staffroom,classroom
    "mode": String, //play/edit
    "duration": Int // Timespent on session
}
```
Sample:
```javascript
{
    "eid": "END",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "visitorId": "visitor-1",
    "profileId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
    "profileType": "STUDENT",
    "stallId": "CLASSROOM",
    "classroomId": "grade1",
    "objectId": "do_53487589875983478",
    "edata": {
        "progress": 100,
        "duration": 1354,
        "type": "classroom",
        "mode": "play"
    }
}
```

**ASSESS**
```javascript
{
    "id": String, // Assessment id
    "type": String, // assessment/quiz 
    "title": String, // Assessment title
    "score": Int, // Evaluated score
    "maxscore": Int, // Defined score to this assessment/question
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
    "visitorId": "visitor-1",
    "profileId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
    "profileType": "STUDENT",
    "stallId": "CLASSROOM",
    "classroomId": "grade1",
    "objectId": "do_53487589875983478",
    "edata": {
        "maxscore": 10,
        "title": "Adition of two number",
        "score": 2,
        "type": "assessment",
        "id": "item_34758349759743854",
        "pass": "no",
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