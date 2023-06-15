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
`key` in headers should be your `api-key` from the config. Sends `400 Bad Request` if key is not present or is invalid.
### Methods
#### POST /cmd
Body should look like:
```json
{
    "command": "say Hello, world!"
}
```
`command` - The command to send to the server