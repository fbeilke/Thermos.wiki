# User authentication

## Authenticate existing user
- Route (GET '/auth/')
- Successful auth returns:  
```
 { id, blogName, email, profilePictureUrl}
```
- Unsuccessful auth returns:  
```
{"message": "No logged in user"}
status = 401
```
