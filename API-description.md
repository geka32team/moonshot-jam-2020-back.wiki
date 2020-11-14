## Prerequisites
All requests require `Content-Type: application/json` HTTP header.  
All requests should use `POST` HTTP method until another one is specified.  
Params are sent as a JSON-encoded string.  

## API responses
Every API method returns JSON-encoded string as its response. Response's properties are as follow:
* `status` - status code. Normal status codes are 2XX. Errors are 4XX.
    * type _**integer**_
    * mandatory
* `message` - error message if an error happened
    * type _**_string_**_
    * mandatory if an error happened
* method specific set of attributes
    * optional

## register
Register a new user.

**Authorization**:  
Not needed.

**Endpoint**:  
`/api/register`

**Params**:
* `username`
    * type _**string**_
    * required
* `password`
    * type _**string**_
    * required

**Return**:  
No method specific attributes.

## signin
Sign-in as a register user and create a session.

**Authorization**:  
Not needed.

**Endpoint**:  
`/api/signin`

**Params**:
* `username`
    * type _**string**_
    * required
* `password`
    * type _**string**_
    * required

**Return**:  
No method specific attributes.

## signout
Sign out a signed in user. Clear a session if any exists.

**Authorization**:  
Not needed.

**Endpoint**:  
`/api/signout`

**Params**:
No params.

**Return**:  
No method specific attributes.