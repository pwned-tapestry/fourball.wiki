#### GET
###### List all schedules with available tee times

```
/api/coursesWithTeeTimes
```

##### Returns
```
{
  _id: ObjectId
  name: String
  description: String
  location: [latitude(Number), longitude(Number)]
  address: String
  teetimes: [TeeTimes]
```
```
TeeTimes:
    {
      _id: ObjectId
      time: String - teetime in'HHMM's
      reserved: Boolean 
      reservedBy: String
      players: [String] - array of mobile phone numbers of invited players
      numPlayers: Number - defaults to 4
    }
```

###### List all schedules with available tee times

```
/api/teetimes/:teetimeId/:cell
```

##### Response
Redirects to confirmation page
```
/courseInput/confirm.html
```
