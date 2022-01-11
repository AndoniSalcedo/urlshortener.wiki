# Api Documentation
 
## /api/shorter
 
Parameters:
 
* `url: String` - This is a string that contains the url to short.
* `qr: Boolean` - True if the user wants to create Qr associated with the field url.
 
Return:
 
__CREATED_201__
`url: String` - hashed url returned
 
## /user/shorter
 
Headers:
 
"Authorization" : "Bearer [TOKEN]"
 
Parameters:
 
* `url: String` - This is a string that contains the url to short.
* `qr: Boolean` - True if the user wants to create Qr associated with the field url.
 
Return:
 
__CREATED_201__:
`url: String` - hashed url returned
 
## /qr
 
Parameters: 
 
* `url: String` - This is a string that contains the url
 
Return:
 
__CREATED_201__:
 
`qr: String` - bitmap of the Qr associated to the field url
 
## /user/urls
 
Headers:
 
"Authorization" : "Bearer [TOKEN]"
 
Return:
 
__NOT_FOUND_404__
 
Error: user is not in the database 
 
__OK_200__
 
`urls: ArrayList<String>` : All the Urls associated to the current user
 
## /auth
 
Parameters: 
 
* `email: String` : email of the new user, should not be repeated.
* `name: String` : name of the new user.
* `password: String` : password of the new user.
 
Return:
 
__CONFLICT_409__
 
Error: email already exist
 
__CREATED_201__
 
User created!
 
## /login
 
Parameters: 
 
* `email: String` : email of the user to authenticate.
* `password: String` : password of the user to authenticate.
 
Return:
 
__NOT_FOUND_404__
 
Error: email is not in the database 
 
__UNAUTHORIZED_401__
 
Error: password do not coincide
 
__OK_200__
 
`accessToken: String` : "Bearer [TOKEN]" token to authenticate the user

## /obtain

__OK_200__ return two random adds 

