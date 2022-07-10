## PlacePublishing
Used to access data stores.
create like this:
```py
DataStoreService = rblx_opencloud.DataStoreService(universe="universe-id-here")
```

### Properties
|Name |Type |Description |
|---|---|---|
|universe |int|the ID of the targeted game/universe.|

***
### savePlace(*place:int, file*) > int
uploads an `.rblx` file to Roblox, saves it as the place and returns the version number.

|Parameters|Type |Description |
|---|---|---|
|place|int|The place id to save the file to|
|file|file|`.rblx` file opened as `rb`|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### publishPlace(*place:int, file*) > int
uploads an `.rblx` file to Roblox, saves & publishes it as the place, and returns the version number.

|Parameters|Type |Description |
|---|---|---|
|place|int|The place id to save the file to|
|file|file|`.rblx` file opened as `rb`|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

## Example
this example will get the key 'key-name' in the datastore 'datastore-name', print it and the [[metadata|DataStoreService#metadata]], then it'll set the key's value to "data" and finally it'll remove it.
```py
# import the libaray and give it the key; PROTIP: the key should be stored in an environ value
import rblx_opencloud
rblx_opencloud.api_key = "totally-legit-key-right-here"

# create a DataStoreService instance with your universe ID
DataStoreService = rblx_opencloud.DataStoreService(universe=1)

# get the datastore optionally with a scope; scope defaults to global in roblox
experiment = DataStoreService.getDataStore("datastore-name", scope="global")

# this will get a key called 'key-name'
value, metadata = experiment.get("key-name")
print(value, metadata)

# this will set a key called 'key-name' with data 'data' and user IDs as ROBLOX's user ID
version = experiment.set("key-name", "data", users=[1])

# deletes the key
experiment.remove("key-name")
```py
import rblx_opencloud
rblx_opencloud.api_key = "api-key-from-step-1"

#create a PlacePublishing object with your universe
PlacePublishing = rblx_opencloud.PlacePublishing(universe="universe-id-here")

#opens the .rbxl file as 'rb' and saves it to the place
with open("path-to/place-file.rbxl", "rb") as file:
    version = PlacePublishing.savePlace("place-id-here", file)
```