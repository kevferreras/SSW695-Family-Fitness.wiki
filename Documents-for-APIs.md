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


Could be modified in a more modular way for incoming APIs.

all data is in the development database SQLite, updated and shared before the production phase.
