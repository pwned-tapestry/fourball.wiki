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
##### Response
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

#### POST
```
###### List courses within a given radius of mobile phone(up to a specified maximum number of courses)

```
/api/course/sortedCourses
```

Name | Description
--------- | -----------
miles | radius in which to search for courses
limit | the maximum number of courses to return in the response
coordinates | a 2d array with the geospatial coordinates of the user's mobile phone

##### Response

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
