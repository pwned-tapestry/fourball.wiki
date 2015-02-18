## Courses


```
{
  _id: ObjectId
  name: String,             - course name
  description: String,      - facility description
  address: String           - short address (City, ST)
}
```

- data attached directly to http body object as JSON data

#### GET

```
/api/course             - get all courses
/api/course/:id         - get course by id
```

Parameter | Description
--------- | -----------
id | _id value for golf course

##### Returns

(error, course[s])

#### POST
```
/api/course
```



| Field name | Description |
| ---------- | ----------- |
| name | String - Golf Course Name |
| description | String - Short description of facility |
| address | String - Short address (City, ST) |

##### Returns

(error, newCourse)


#### PUT
```
/api/course/:id
```
| Field name | Description |
| ---------- | ----------- |
| :id |  [Param] Course _id as Mongo ObjectId - Passed as parameter |
| [name] | String - new name |
| [description] | String - new description |
| [address] | String - new address |

##### Returns

(error, Number of rows changed)
