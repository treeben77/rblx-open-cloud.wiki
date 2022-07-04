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
### listDataStores(*prefix=""*) > list\[[[DataStore|DataStore]]\]
Lists all [[DataStore|DataStore]]s in the expirence, can be optionally filtered with a prefix. Data Stores will have the `created` property.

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

### getDataStore(*name:str, scope:str="global"*) >[[DataStore|DataStore]]
Returns a [[DataStore|DataStore]] with the provided name. It will **not** have the `created` property.

Roblox equivalent: [DataStoreService:GetDataStore()](https://developer.roblox.com/en-us/api-reference/function/DataStoreService/GetDataStore)
|Parameters|Type |Description |
|---|---|---|
|name|str|The data store name. Use `""` if you're accessing the global data store.|
|scope|str|The scope to seperate the data store. Deafults to `"global"`.|