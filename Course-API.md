## Course
```
{
  _id: ObjectId
  name: String,             - course name
  description: String,      - facility description
  address: String           - short address (City, ST)
  location: {}              - geospatial location of course 
}

```

```
location: {
    type: [Number]       - Array containing longitude and latitude of course
    index: '2d'          - '2d coordinate' allows querying and store geoJSON, 
  }
```

- data attached directly to http body object as JSON data

#### GET
###### List all courses
```
/api/course
```
##### Returns
```
(error, courses)
```
###### Retrieve one course
```
/api/course/:id
```
Parameter | Description
--------- | -----------
id | _id value for golf course


```
/api/course/sortedCourses    - expects request.body, an object:
                             {miles: num, limit: num, coordinates [num, num]}; 
                             returns JSON, in an ordered array, with
                             "limit" courses within "miles" miles, from the specified coordinate.
```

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
