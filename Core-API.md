#### GET
###### List all schedules with available tee times

```
/api/coursesWithTeeTimes
```

##### Returns
```
{
  _id: ObjectId
  courseId: ObjectId    - course._id
  name:
  description:
  address:
  teetimes: [TeeTimes]
```
```
TeeTime:
    {
      time: String              - teetime in 'HHMM'
      user: ObjectId / null
      players: number
      _id: ObjectId
    }
```
