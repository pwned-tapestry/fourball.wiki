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
      user: ObjectId        - user._id
      players: Number       - number of players
    }
```
* TeeTime.user = null when available / user._id when booked

#### GET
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
##### Return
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
