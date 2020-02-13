## DevCon Event Envelope
```javascript

{
    "eid": String,
    "mid": String,
    "ets": Long,
    "did": String,
    "profileId": String, // Visitor Id
    "stallId": String, //Stall unique id
    "ideaId": String, //Idea unique id
    "sid": String, // Unique id for each game session (Present only for quiz)
    "contentId": String,
    "contentType": String,
    "contentName": String,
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
    "profileId": "visitor-1",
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
    "profileId": "visitor-1",
    "stallId": "STA2",
    "ideaId": "IDE1",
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
    "profileId": "visitor-1",
    "stallId": "STA2",
    "ideaId": "IDE1",
    "contentId": "do_53487589875983478",
    "contentType": "Content",
    "contentName": "content-1",
    "subject": "Science",
    "grade": "Class-6",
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
    "profileId": "visitor-1",
    "stallId": "STA3",
    "ideaId": "IDE1",
    "sid": "Session20",
    "contentId": "do_53487589875983478",
    "contentType": "AssessmentItem",
    "contentName": "Assessment1",
    "edata": {
        "duration": 110,
        "score": 5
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
    "profileId": "visitor-1",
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
    "profileId": "visitor-1",
    "stallId": "STA3",
    "ideaId": "IDE1",
    "edata": {
        "points": "5"
    }
}
```