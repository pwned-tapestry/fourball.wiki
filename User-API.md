## Users

```
{
  _id: ObjectId,
  cell: String      - Cell number (unique)
  first: String     - First name
  last: String      - Last name
}
```

#### GET
###### List all users
```
/api/user
```
##### Response
(error, user[s])

###### List one user
```
/api/user/:cell
```
#### POST
###### Create a user
```
/api/user
```
| Field name | Description |
| ---------- | ----------- |
| cell | String - cell number |
| first | String - first name |

##### Response
```
(error, newUser)
```

#### PUT
###### Update a user
```
/api/user/:cell
```
| Field name | Description |
| ---------- | ----------- |
| :cell | [Param] String - cell used to find user |
| [cell] | String - new cell number |
| [first] | String - new first name |

##### Response
```
(error, number of rows changed)
```