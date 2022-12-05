# APIs in workout application #
## Get all users' partial attributes from the database ## 

### The input of the allUserFeeds:
http://localhost:8000/api/allUserFeeds

### The output of allUserFeeds: a list of objects
```
[
    {
        "workout_account_id": 1,
        "name": "test1's plan",
        "workout_type": "running",
        "workout_duration": "00:00:30",
        "total_distance": 4,
        "gps_coordinates": "23.3434"
    },
    {
        "workout_account_id": 2,
        "name": "test2's plan",
        "workout_type": "swimming",
        "workout_duration": "00:00:45",
        "total_distance": 3,
        "gps_coordinates": "56.34765"
    },
    {
        "workout_account_id": 3,
        "name": "test3's plan",
        "workout_type": "weight lifting",
        "workout_duration": "00:00:34",
        "total_distance": 3,
        "gps_coordinates": "56.34765"
    },
    {
        "workout_account_id": 4,
        "name": "test4's plan",
        "workout_type": "gym general",
        "workout_duration": "00:00:35",
        "total_distance": 3,
        "gps_coordinates": "23.3434"
    }
]
```

"workout_account_id" using a foreign key to link to the Account sheet.


"name" stands for the workout plan of a user.


"workout_type" is related to the type of user's status.


"total_distance" could be calculated by the geostatic data between the start and end.


"gps_coordinates" is a Charfield in Django that accepts data from the location sensor of a cell phone.


## Post a User's workout to the database ## 

### Input:
```
curl -X POST -d "name=NameOfWorkout&workout_type=Type" http://127.0.0.1:8000/api/logworkout -H 'Authorization: Token 9fc96ad55b2f03ca687ab8fbf643ffbcc4b93d5b'
```

Input parameters:
```
    name = models.CharField('WorkOut Name',max_length=30) # name / description of workout
    workout_type = models.CharField(max_length=30) # type of sport (running, football, tennis, etc)
    workout_intensity = models.IntegerField(blank = True, null = True) # intensity of workout (1-5) 5 is highest
    workout_duration = models.DurationField(blank = True, null = True) 
    start_time = models.DateTimeField(blank = True, null = True) # YYYY-MM-DD HH:MM
    end_time = models.DateTimeField(blank = True, null = True) # YYYY-MM-DD HH:MM
    total_distance = models.IntegerField(blank = True, null = True) # distance in miles
    gps_coordinates = models.CharField(blank = True, null = True) # list of gps coordinates
    workout_account: Set by authenticating the token, if token cannot be authenticated then Null
```

### The output of logworkout is the list of entered objects returned:

Could be modified in a more modular way for incoming APIs.

all data is in the development database SQLite, updated and shared before the production phase.

```
"name":"RunningWorkout",
"workout_type":"Running",
"workout_intensity":null,
"workout_duration":null,
"start_time":null,
"end_time":null,
"total_distance":null,
"gps_coordinates"
```

## create and get groups API ##
The input of the creategetgroup:
### 1.using the "POST" request
http://ec2-54-161-61-21.compute-1.amazonaws.com:8000/api/creategetgroup

don't forget to add authentication info in header

### output of POST:
```
{
    "name": "",
    "member": 3,
    "group_description": ""
}
```
### 2.using the "GET" request:
http://ec2-54-161-61-21.compute-1.amazonaws.com:8000/api/creategetgroup

### output of GET:
```
[    {
        "name": "",
        "member": 3,
        "group_description": ""
    },
    {
        "name": "newGroup",
        "member": 4,
        "group_description": ""
    },
    {
        "name": "newGroup",
        "member": 4,
        "group_description": "newgroup created by test1"
    }
]
```
 