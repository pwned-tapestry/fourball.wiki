##### Get Courses and Tee Times
```
/api/getCoursesWithTeeTimes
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
