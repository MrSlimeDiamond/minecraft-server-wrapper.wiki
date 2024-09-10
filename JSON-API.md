# JSON API
There is a JSON API for sending commands to the server.

## Configuration
in `wrapper_config.ini`
```ini
api-port = 7867
api-key = supersecretkey
```
## API
### Authentication
`X-API-Key` in headers should be your `api-key` from the config. Sends `400 Bad Request` if key is not present or is invalid.
### Methods
#### POST /sendcmd
Body should look like:
```json
{
    "command": "say Hello, world!"
}
```
`command` - The command to send to the server

Curl example:
```
$ curl -X POST http://127.0.0.1:7867/sendcmd --header "Content-Type: application/json" 
--header "X-API-Key: supersecretkey" -d '{"command": "say Hello"}' -v
```

```
Note: Unnecessary use of -X or --request, POST is already inferred.
*   Trying 127.0.0.1:7867...
* Connected to 127.0.0.1 (127.0.0.1) port 7867
> POST /sendcmd HTTP/1.1
> Host: 127.0.0.1:7867
> User-Agent: curl/8.8.0
> Accept: */*
> Content-Type: application/json
> X-API-Key: supersecretkey
> Content-Length: 24
> 
* upload completely sent off: 24 bytes
< HTTP/1.1 200 OK
< content-type: application/json
< server: Rocket
< x-frame-options: SAMEORIGIN
< permissions-policy: interest-cohort=()
< x-content-type-options: nosniff
< content-length: 14
< date: Tue, 10 Sep 2024 01:38:18 GMT
< 
* Connection #0 to host 127.0.0.1 left intact
{"status":200}
```