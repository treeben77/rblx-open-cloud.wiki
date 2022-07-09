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
### listDataStores(*prefix=""*) > list\[[[DataStore|DataStoreService]]\]
Lists all [[DataStore|DataStoreService]]s in the expirence, can be optionally filtered with a prefix. Data Stores will have the `created` property.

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

### getDataStore(*name:str, scope:str="global"*) > [[DataStore|DataStoreService]]
Returns a [[DataStore|DataStoreService]] with the provided name. It will **not** have the `created` property.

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

### listKeys(self, prefix:str="") > list
Roblox equivalent: [DataStoreService:GetDataStore()](https://developer.roblox.com/en-us/api-reference/function/DataStoreService/GetDataStore)
|Parameters|Type |Description |
|---|---|---|
|prefix|str|The data store name. Use `""` if you're accessing the global data store.|

rest coming later