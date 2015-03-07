## User

```
{
  _id: ObjectId,
  cell: String      - Cell number (unique)
  first: String     - First name
  last: String      - Last name
}
```
<br></br>

#### GET
##### List all users
```
/api/user
```
###### Response
```
(error, users)
```

<br></br>

##### List one user
```
/api/user/:cell
```
###### Response
```
(error, user)
```

<br></br>

#### POST
##### Create a user
```
/api/user
```
| Field name | Description |
| ---------- | ----------- |
| cell | String - cell number |
| first | String - first name |

###### Response
```
(error, newUser)
```
<br></br>

#### PUT
##### Update a user
```
/api/user/:cell
```
| Field name | Description |
| ---------- | ----------- |
| :cell | [Param] String - cell used to find user |
| [cell] | String - new cell number |
| [first] | String - new first name |

###### Response
```
(error, number of rows changed)
```