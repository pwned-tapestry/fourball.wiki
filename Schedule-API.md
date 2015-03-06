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

#### GET
```
/api/schedule

```
##### Returns
(error, schedules)

```
/api/schedule/:id/:date
/api/schedule/:id/:date/:start/:end
```
| Field name | Description |
| ---------- | ----------- |
| :id | [Param] ObjectId    - CourseId |
| :date | [Param] String    - date in 'MMDDYYYY' format|
| :start | [Param] String   - start time in 'HHMM' format|
| :end | [Param] String     - end time in 'HHMM' format|
##### Returns
(error, schedule)

#### POST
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

##### Returns
(error, schedule object with populated teetimes)

```
/api/schedule/search
```

| Field name | Description |
| ---------- | ----------- |
| property name | [String] -  |

##### Returns
(error, Thing)

```
/api/schedule/twilioConfirmation
```
| Field name | Description |
| ---------- | ----------- |
| firstName | String - first name of mobile app user |
| cell | cell phone number of mobile app user |

##### Returns
(error, 404, "Twillio confirmation message sent.")
