> **SeatMap Authentication**
>
> How client connection to server

# Summary
- This spec is used for API specification

## Server error
### Server Internal Server Error:
- Status code 500
````json
{
    "success": false,
    "message": "Server error. Please try again",
}
````
### Unable to find user or map specified
- Status code 404
````json
{
    "success": false,
    "message": "Not found. Please try again",
}
````
## Login
### POST: `/user/login`

- The API is used when a user want to sent a login request.

- Params:

|Params	|Type	|Require|
|--------------|-------|------|
|username|	string|	true|
|password	|string|	true|

- Response:

  - Success
    - Status code: 200
````json
{
    "success": true,
    "message": "Done!",
    "user": "thisUser",
    "token": "accessToken",
}
````
  - Failure
    - Status code: 200
````json
{
    "success": true,
    "message": "Fail!",
}
````

> AccessToken is interpreted as a key to perform different request (authentication that it is a request sent by a logged in user)
>
>

### GET: `/user`

- Request:

  - Headers: 
````json
{
    "Authorization": "accessToken"
}
````
- Response:

  - Success
    - Status code: 200
````json
{
    "success": true,
    "message": "Done!",
    "users": "allUser",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### GET: `/map`

- Request:

  - Headers: 
````json
{
    "Authorization": "accessToken",
}
````
  - Response:

    - Success
      - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
   "mapModel": "allMap"
}
````


  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### POST: `/user`

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|fullname|	string|	true|
|role|string|	true|
|username|	string|	true|
|password|string|	true|
|image|	string|	true|

  - Headers:
````json 
{
    "Authorization": "accessToken",
}
````

- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### POST: `/map`

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|name|string|	true|
|width|	string|	true|
|height|	string|	true|
|maxSeat|string|	true|
|layout|	JSON|	true|

  - Headers: 
````json
{
    "Authorization": "accessToken",
}
````

- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### PUT: `/user`

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|_id|	string|	true|
|image|string|	true|
|fullname|	string|	true|
|role|string|	true|

  - Headers: 
````json
{
    "Authorization": "accessToken",
}
````
- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### PUT: `/map`

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|_id|	string|	true|
|name|string|	true|
|width|	string|	true|
|height|string|	true|
|maxSeat|string|	true|
|layout|	JSON|	true|

  - Headers: 
````json
{
    "Authorization": "accessToken"
}
````

- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### DELETE: `/user`

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|_id|	string|	true|

  - Headers: 
````json
{
    "Authorization": "accessToken",
}
````

- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### DELETE: `/map`

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|_id|	string|	true|

  - Headers: 
````json
{
    "Authorization": "accessToken",
}
````

- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````

### POST: `/user/logout/`

- Request:

  - Headers: 
````json
{
    "Authorization": "accessToken"
}
````

- Response:

  - Success
    - Status code: 200
````json
{
   "success": true,
   "message": "Done!",
}
````

  - Failure 1
    - When this token is sent by a user that is not in the list of allowed tokens.
    - Status code: 401
````json
{
    "Unauthorized"
}
````
  - Failure 2
    - When the token is not valid in the format our token should be in
    - Status code: 403
````json
{
   "Forbidden" 
}
````


## Some notes for the access token:
A token representing a user who is already logged in in the system, if the same user logins again, this token will be deleted (for that user)
