List many considerations for the next version of ChRIS.


## Separate Plugins from ChRIS

### Stand Alone Plugins?

### Each Plugin has its own viewer

## Separate Front and Back End

### Client side rendering

### Web API


## Developer Concerns

### Easy To Deploy

### Testing

### Integrate Gulp/Grunt + any automation tools

### meaningful errors


## Single cluster user?


## Single server user?
* first time a user logs in, we ask user for his password
* store it (encrypted) in the database somehow
* on login, we check user credentials against the db
* if valid we give him a token
* token expires after N minutes inactive
* during this time any call to the API with valid username + token combination works.


## $$$

### Private plan

### User space size on FS

### Number of feeds in total

### Number of running jobs in //

### More advanced viewers?
* how as client side rendered?

### More options?