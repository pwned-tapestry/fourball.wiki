## Schedule
```
{
  _id: ObjectId
  courseId: ObjectId        - Course._id
  date: String              - date in 'MMDDYYYY' format
  teetimes: [TeeTime]
}
```
```
TeeTime:
    {
      time: String          - military time 'HHMM' format
      reserved: Boolean     - default: false
      reservedBy: String    - mobile phone number
      numPlayers: Number    - default 4 
      players: [String]     - mobile phone numbers of invitees
    }
```
* TeeTime.reserved = false when available true when booked
<br></br>

#### GET
##### List all schedules for all courses
```
/api/schedule

```
###### Response

```
(error, schedules)
```

<br></br>

##### List all schedules for a course on given date
```
/api/schedule/:id/:date
```
| Field name | Description |
| ---------- | ----------- |
| :id | [Param] ObjectId    - CourseId |
| :date | [Param] String    - date in 'MMDDYYYY' format|

###### Response
```
(error, schedule)
```
<br></br>

##### List all schedules for a course on given date between a start and end time
```
/api/schedule/:id/:date/:start/:end
```
| Field name | Description |
| ---------- | ----------- |
| :id | [Param] ObjectId    - CourseId |
| :date | [Param] String    - date in 'MMDDYYYY' format|
| :start | [Param] String   - start time in 'HHMM' format|
| :end | [Param] String     - end time in 'HHMM' format|

###### Response
```
(error, schedule)
```
<br></br>

#### POST
##### Create a new daily course schedule
```
/api/schedule
```
| Field name | Description |
| ---------- | ----------- |
| id | ObjectId - Course._id |
| date | String - date in 'MMDDYYYY' format |
| start | String - first teetime in 'HHMM' format |
| end | String - last possible teetime in 'HHMM' format |
| interval | Number - time in minutes betweeen teetimes |

###### Response
```
(error, schedule object with populated teetimes)
```
<br></br>

##### Send a confirmation SMS using the Twilio API
```
/api/schedule/twilioConfirmation
```
| Field name | Description |
| ---------- | ----------- |
| firstName | String - first name of mobile app user |
| cell | String - cell phone of mobile app user |

###### Response
```
(error, "Twillio confirmation message sent.")
```