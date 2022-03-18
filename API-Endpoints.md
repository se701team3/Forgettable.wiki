# API Endpoint Summary

TODO: Write short description incl. base URL, firebase auth etc.

## Users
| Route | Description | Path Parameter | Request Header | Request Payload | Response Payload |
| --- | --- | --- | --- | --- | --- | 
| `GET /api/users` | Get the currently signed in User | N/A | firebase token | N/A |`202 Found` if success, with ```{_id: string, first_name: string, last_name: string }``` or `404 Not Found` if user not found |
| `POST /api/users` | Create/register one user with Firebase and store in db | N/A | firebase token | `{ first_name: string, last_name: string }` | `201 Created` if success, with `{ _id: string, first_name: string, last_name: string }` or `400 Bad Request` |


## Persons
| Route | Description | Path Parameter | Request Header | Request Payload | Response Payload |
| --- | --- | --- | --- | --- | --- | 

### GET /persons

### GET /persons/:id

### POST /persons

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