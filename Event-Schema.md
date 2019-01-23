## DevCon Event Envelope
```javascript

{
    "eid": String,
    "ets": Long,
    "did": String,
    "dimensions": {
        "visitorId": String, // Visitor Id
        "visitorName": String, // Visitor Name
        "studentId": String,
        "studentName": String,
        "teacherId": String,
        "teacherName": String,
        "parentId": String,
        "parentName": String,
        "stallId": String, //Stall unique id
        "stallName": String, //Stall name
        "ideaId": String, //Idea unique id
        "ideaName": String, //Idea name
        "classroomId": String, // Present only if stallId=CLASSROOM
        "school": String, // School Name
        "district": String, // District Name
        "period": String,
        "topics": List[String], // Topics covered by teacher
        "subject": String, // Teacher specific subject
        "grade": String // Teacher specific grade 
    },
    "content": { // Optional.
        "id": String, // Content Id
        "name": String, // Content Name
        "type": String, // Content Type
        "topics": List[String], // topics covered in this content
        "subject": String,
        "grade": String 
    },
    "edata": EDATA
}
```

### Types of events:
- **DC_REGISTER**
- **DC_START**
- **DC_ATTENDANCE**
- **DC_ENGAGEMENT**
- **DC_PERFORMANCE**
- **DC_BUY**
- **DC_FEEDBACK**

### EDATA

**DC_START** 
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_START",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "visitorId": "visitor-1",
        "visitorName": "visitor-1"
        "studentId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
        "studentName": "STU1",
        "stallId": "STA2",
        "stallName": "Classroom",
        "ideaId": "IDE1",
        "ideaName": "APPU Classroom",
        "classroomId": "grade1",
        "school": "school-1",
        "district": "Bangalore",
        "period": "P1"
        "topics": ["T1", "T2"],
        "subject": "Geography",
        "grade": "4"
    },
    "edata": {
    }
}
```

**DC_ATTENDANCE**
```javascript
{
    "value": Int // % of attendance 0 or 100
}
```
Sample:
```javascript
{
    "eid": "DC_ATTENDANCE",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "visitorId": "visitor-1",
        "visitorName": "visitor-1"
        "studentId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
        "studentName": "STU1",
        "stallId": "STA2",
        "stallName": "Classroom",
        "ideaId": "IDE1",
        "ideaName": "APPU Classroom",
        "classroomId": "grade1",
        "school": "school-1",
        "district": "Bangalore",
        "period": "P1"
        "topics": ["T1", "T2"],
        "subject": "Geography",
        "grade": "4"
    },
    "edata": {
        "value": 100
    }
}
```

**DC_ENGAGEMENT**
```javascript
{
    "value": Int,  // % of engagement
    "duration": Int // TimeSpent on content in seconds
}
```
Sample:
```javascript
{
    "eid": "DC_ENGAGEMENT",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "visitorId": "visitor-1",
        "visitorName": "visitor-1"
        "studentId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
        "studentName": "STU1",
        "stallId": "STA2",
        "stallName": "Classroom",
        "ideaId": "IDE1",
        "ideaName": "APPU Classroom",
        "classroomId": "grade1",
        "school": "school-1",
        "district": "Bangalore",
        "period": "P1"
        "topics": ["T1", "T2"],
        "subject": "Geography",
        "grade": "4"
    },
    "content": {
        "id": "do_53487589875983478",
        "name": "content-1",
        "type": "Content",
        "topics": ["T1", "T2"],
        "subject": "Geography",
        "grade": "4"
    },
    "edata": {
        "value": 80,
        "duration": 110
    }
}
```

**DC_PERFORMANCE**
```javascript
{
    "value": Int,  // % of performance
    "duration": Int // TimeSpent on item in seconds
}
```
Sample:
```javascript
{
    "eid": "DC_PERFORMANCE",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "visitorId": "visitor-1",
        "visitorName": "visitor-1"
        "studentId": "ee6bf8fa-48ce-4c58-9d51-6187f0c98813",
        "studentName": "STU1",
        "stallId": "STA2",
        "stallName": "Classroom",
        "ideaId": "IDE1",
        "ideaName": "APPU Classroom",
        "classroomId": "grade1",
        "school": "school-1",
        "district": "Bangalore",
        "period": "P1"
        "topics": ["T1", "T2"],
        "subject": "Geography",
        "grade": "4"
    },
    "content": {
        "id": "do_53487589875983478",
        "name": "content-1",
        "type": "Content",
        "topics": ["T1", "T2"],
        "subject": "Geography",
        "grade": "4"
    },
    "edata": {
        "value": 80,
        "duration": 110
    }
}
```

**CLASSROOM WORKFLOW**
```javascript
    DC_START 
    -
    -
    DC_ATTENDANCE 
    -
    DC_ENGAGEMENT 
    -
    DC_PERFORMANCE
```