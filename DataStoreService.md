## DataStoreService
Used to access data stores.
create like this:
```py
DataStoreService = rblx_opencloud.DataStoreService(universe="universe-id-here")
```
> **Note:** Unfortunately, Roblox does not have support for ordered data stores, yet,

### Properties
|Name |Type |Description |
|---|---|---|
|universe |int|the ID of the targeted game/universe.|

***
### listDataStores(*prefix=""*) > list\[[[DataStore|DataStoreService#DataStore]]\]
Lists all [[DataStore|DataStoreService#DataStore]]s in the expirence, can be optionally filtered with a prefix. Data Stores will have the `created` property.

Roblox equivalent: [DataStoreService:ListDataStoresAsync()](https://developer.roblox.com/en-us/api-reference/function/DataStoreService/ListDataStoresAsync)
|Parameters|Type |Description |
|---|---|---|
|prefix|str|Only list DataStores with this prefix. Defaults to `""` to not filter.|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### getDataStore(*name:str, scope:str="global"*) > [[DataStore|DataStoreService#DataStore]]
Returns a [[DataStore|DataStoreService#DataStore]] with the provided name. It will **not** have the `created` property.

Roblox equivalent: [DataStoreService:GetDataStore()](https://developer.roblox.com/en-us/api-reference/function/DataStoreService/GetDataStore)
|Parameters|Type |Description |
|---|---|---|
|name|str|The data store name. Use `""` if you're accessing the global data store.|
|scope|str|The scope to seperate the data store. Deafults to `"global"`.|

## DataStore

Roblox equivalent: [GlobalDataStore](https://developer.roblox.com/en-us/api-reference/class/GlobalDataStore)
### Properties
|Name |Type |Description |
|---|---|---|
|name|str|the name of the data store.|
|scope|str|The scope to seperate the data store. Deafults to `"global"`.|
|universe|int|the ID of the targeted game/universe.|
|created|NoneType/int|timestamp of when the data store was created. **will be `NoneType` if returned by getDataStore**. |

### listKeys(*prefix:str=""*) > list
Returns a list of keys for in that scope. **This isn't optimized and will most likely rate limit if you call this on large data stores.**
Roblox equivalent: [DataStore:ListKeysAsync()](https://developer.roblox.com/en-us/api-reference/function/DataStore/ListKeysAsync)
|Parameters|Type |Description |
|---|---|---|
|prefix|str|The data store name. Use `""` if you're accessing the global data store.|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### get(*key:str*) -> tuple[Union[str, dict, list, int, float], dict]
returns the value and [[metadata|DataStoreService#metadata]]
Roblox equivalent: [GlobalDataStore:GetAsync()](https://developer.roblox.com/en-us/api-reference/function/GlobalDataStore/GetAsync)
|Parameters|Type |Description |
|---|---|---|
|key|str|The key to fetch.|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### set(*key:str, value:Union[str, dict, list, int, float], users:list=None, metadata:dict={}*) -> str:
Roblox equivalent: [GlobalDataStore:SetAsync()](https://developer.roblox.com/en-us/api-reference/function/GlobalDataStore/SetAsync)
|Parameters|Type |Description |
|---|---|---|
|key|str|The key to set.|
|value|str, dict, list, int, float|the new value|
|users|list of ints|table of user ids, highly recommended to assist with [GDPR tracking/removal](https://developer.roblox.com/en-us/articles/managing-personal-information).|
|metadata|dict|dictionary of custom metadata. **it'll be removed if not set!**|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### increment(*key:str, increment:Union[int, float], users:list=None, metadata:dict={}*) -> str
If the value is a number, you can increase or decrease it without overwriting it.
|Parameters|Type |Description |
|---|---|---|
|key|str|The key to set.|
|increment|int, float|the number to increase it by; can be negative to decrease it|
|users|list of ints|table of user ids, highly recommended to assist with [GDPR tracking/removal](https://developer.roblox.com/en-us/articles/managing-personal-information).|
|metadata|dict|dictionary of custom metadata. **it'll be removed if not set!**|

|Raises|Description |
|---|---|
|InvalidKey|The api key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### remove(*key:str*) -> str
Deletes the key, but can still be accessed using version history.
|Parameters|Type |Description |
|---|---|---|
|key|str|The key to set.|

|Raises|Description |
|---|---|
|InvalidKey|The api key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### listVersions(*key:str, after:int=0, before:int=0, descending:bool=True*) -> list[dict]
Lists all versions in the past 30 days of a key.
|Parameters|Type|Description |
|---|---|---|
|key|str|The key to get.|
|after|int|Only fetch versions after this epoch timestamp|
|before|int|Only fetch versions before this epoch timestamp|
|descending|bool|`True` if you want the newest first, otherwise oldest will be first.|

|Raises|Description |
|---|---|
|InvalidKey|The api key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

### getVersion(*key:str, version:str*) -> tuple[Union[str, dict, list, int, float], dict]
returns the value and [[metadata|DataStoreService#metadata]] of a specific version.
Roblox equivalent: [GlobalDataStore:GetAsync()](https://developer.roblox.com/en-us/api-reference/function/GlobalDataStore/GetAsync)
|Parameters|Type |Description |
|---|---|---|
|key|str|The key to fetch.|
|version|str|The version ID to fetch.|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

## Metadata
Metadata a dictionary is returned in the 2nd value by [[get|DataStoreService#getkeystr---tupleunionstr-dict-list-int-float-dict]] and [[getVersion|DataStoreService#getversionkeystr-versionstr---tupleunionstr-dict-list-int-float-dict]] functions. It contains the current version ID, created & updated timestamp, userids and metadata.
|Keys|Type |Description |
|---|---|---|
|version|str|the entry's version ID|
|created|int|The epoch timestamp of when the key was first created|
|updated|int|The timestamp of when this version was created|
|userids|list of ints|List of user ids associated with the entry|
|metadata|list|Custom metadata set by the developer.|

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
```