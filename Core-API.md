#### GET
###### List all schedules with available tee times

```
/api/coursesWithTeeTimes
```

##### Response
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
<br></br>

###### Confirm invited player's acceptance after clicking on SMS invite link

```
/api/teetimes/:teetimeId/:cell
```

##### Response
Redirects to confirmation page
```
/courseInput/confirm.html
```
<br></br>
#### POST
###### Create a tee time reservation
```
/bookteetime
```

| Field name | Description |
| ---------- | ----------- |
| teetimeId | String - Tee Time Id |
| cell | String - Cell phone number of mobile app user |

##### Response
```
(error, schedule)
```
<br></br>

###### Send SMS with confirmation link to friends
```
/inviteLinks
```

| Field name | Description |
| ---------- | ----------- |
| teetimeId | String - Tee Time Id |
| cells | [String] Array of cell phone numbers of invited players|

##### Response
```
("Invite links sent to friends by Twillio.")
```
