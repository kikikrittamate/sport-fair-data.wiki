# Response Status Code

|Status Code     |                    Description                     |
|----------------|----------------------------------------------------|
|200 OK          |   HTTP request succeeded                           |
|201 Created     |   New resource creating succeeded                  |
|202 Accepted    |   Recieve the request                              |
|400 Bad Request |   Cannot process the request due to Client error   |
|403 Forbidden   |   Does not have access to the information          |
|404 Not Found   |   The requested resource could not be found        |

# API Examples

request: GET /api/get-all-athlete   
response: status code 200
```
{
    "athlete_id": 1, 
    "name": "Tyler Samuel"
    "gender":"Male"
    "country_id": 1
    "sport":"Swimming"
   },
   {
    "athlete_id": 2, 
    "name": "Tyson Fleming"
    "gender":"Male"
    "country_id": 2
    "sport":"Swimming"
   }
```

request: GET /api/get-all-country   
response: status code 200
```
{
    "country_id": 1, 
    "country_name": "Latvia"
   },
   {
    "country_id": 2, 
    "country_name": "Tuvalu"
   }
```

request: GET /api/athlete/{athlete_id}   
response: status code 200 

```
{
    "athlete_id": 1, 
    "name": "Tyler Samuel"
    "gender":"Male"
    "country_id": 1
    "sport":"Swimming"
   }
```

