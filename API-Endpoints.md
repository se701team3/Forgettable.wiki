# API Endpoint Summary

TODO: Write short description incl. base URL, firebase auth etc.

## Users
| Route | Description | Path Parameter | Request Header | Request Payload | Response Payload |
| --- | --- | --- | --- | --- | --- | 
| `GET /api/users` | Get the currently signed in User | N/A | firebase token | N/A |`202 Found` if success, with `{_id: string, first_name: string, last_name: string }` or `404 Not Found` if user not found |
| `POST /api/users` | Create/register one user with Firebase and store in db | N/A | firebase token | `{ first_name: string, last_name: string }` | `201 Created` if success, with `{ _id: string, first_name: string, last_name: string }` or `400 Bad Request` |


## Persons
| Route | Description | Path Parameter | Request Header | Request Payload | Response Payload |
| --- | --- | --- | --- | --- | --- | 
| `GET /api/persons/` | Get all Persons associated with an authenticated User, can filter with the `term` param | id | firebase token | `{ term: string }` |`200 OK` if success, with ![response2](https://user-images.githubusercontent.com/57572181/158990992-91bbb693-fef6-4937-86f0-73ec8aa19bb2.png) <br>`401 Unauthorized` If User not authenticated<br>`404 Not Found` If User not found |
| `GET /api/persons/:id` | Get one Person associated with an authenticated User | id | firebase token | N/A |`200 OK` if success, with ![response](https://user-images.githubusercontent.com/57572181/158991090-7027811f-ed58-46a7-85da-955879bc1199.png)<br>`401 Unauthorized` If User not authenticated<br>`404 Not Found` If User not found |
| `POST /api/persons` | Create one Person and associate it with the given User | N/A | firebase token | ![request](https://user-images.githubusercontent.com/57572181/158991441-9b8ecdd2-e0dc-4255-a8d9-d7842398d798.png) | `200 OK` if success, with ![response](https://user-images.githubusercontent.com/57572181/158991090-7027811f-ed58-46a7-85da-955879bc1199.png)<br>`400 Bad Request`If Person could not be created<br>`409 Conflict`If Person could not be stored in the User |

### PUT /persons/:id

### DELETE /persons/:id

## Encounters
| Route | Description | Path Parameter | Request Header | Request Payload | Response Payload |
| --- | --- | --- | --- | --- | --- | 

### GET /encounters

### GET /encounters/:id

### POST /encounters

### PUT /encounters/:id

### DELETE /encounters/:id