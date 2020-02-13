## DevCon Event Envelope
```javascript

{
    "eid": String,
    "mid": String,
    "ets": Long,
    "did": String,
    "dimensions": {
        "profileId": String, // Visitor Id
        "profileName": String, // Visitor Name
        "stallId": String, //Stall unique id
        "stallName": String, //Stall name
        "ideaId": String, //Idea unique id
        "ideaName": String, //Idea name
        "gameSession": String // Unique id for each game session (Present only for quiz)
    },
    "object": { // Optional.
        "id": String, // Content Id
        "name": String, // Content Name
        "type": String, // Content Type
        "subject": String,
        "grade": String 
    },
    "edata": EDATA
}
```

### Types of events:
- **DC_REGISTER**
- **DC_VISIT**
- **DC_ENGAGEMENT**
- **DC_ASSESS**
- **DC_EXIT**
- **DC_EARN**

### EDATA

**DC_REGISTER** 
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_REGISTER",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "profileId": "visitor-1",
        "profileName": "Visitor-1"
    },
    "edata": {
    }
}
```

**DC_VISIT**
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_VISIT",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "profileId": "visitor-1",
        "profileName": "Visitor-1"
        "stallId": "STA2",
        "stallName": "SCHOOL",
        "ideaId": "IDE1",
        "ideaName": "Classroom"
    },
    "edata": {
    }
}
```

**DC_ENGAGEMENT**
```javascript
{
    "duration": Int // TimeSpent on content in seconds
}
```
Sample:
```javascript
{
    "eid": "DC_ENGAGEMENT",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "profileId": "visitor-1",
        "profileName": "Visitor-1"
        "stallId": "STA2",
        "stallName": "SCHOOL",
        "ideaId": "IDE1",
        "ideaName": "Classroom"
    },
    "object": {
        "id": "do_53487589875983478",
        "name": "content-1",
        "type": "Content",
        "subject": "Science",
        "grade": "Class-6"
    },
    "edata": {
        "duration": 110
    }
}
```

**DC_ASSESS**
```javascript
{
    "duration": Int, // TimeSpent to answer in seconds
    "score": Int 
}
```
Sample:
```javascript
{
    "eid": "DC_ASSESS",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "profileId": "visitor-1",
        "profileName": "Visitor-1"
        "stallId": "STA3",
        "stallName": "GAMES",
        "ideaId": "IDE1",
        "ideaName": "MULTIPLAYER QUIZ",
        "gameSession": "Session20"
    },
    "object": {
        "id": "do_53487589875983478",
        "name": "Assessment1",
        "type": "AssessmentItem",
        "subject": "Science",
        "grade": "Class-6"
    },
    "edata": {
        "duration": 110
    }
}
```

**DC_EXIT** 
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_EXIT",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "profileId": "visitor-1",
        "profileName": "Visitor-1"
    },
    "edata": {
    }
}
```

**DC_EARN**
```javascript
{
    "points": Int  // points earned
}
```
Sample:
```javascript
{
    "eid": "DC_EARN",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "dimensions": {
        "profileId": "visitor-1",
        "profileName": "Visitor-1"
        "stallId": "STA3",
        "stallName": "GAMES",
        "ideaId": "IDE1",
        "ideaName": "MULTIPLAYER QUIZ"
    },
    "edata": {
        "points": "5"
    }
}
```