## MessagingService
used to save or publish places.

### Properties
|Name |Type |Description |
|---|---|---|
|universe |int|the ID of the targeted game/universe.|

***
### publish(*topic:str, data:str*):
publishes an message to the given topic. **only live servers will recieve thesse messages, not studio.**

|Parameters|Type |Description |
|---|---|---|
|topic|str|The topic to publish this message to, can only be alphanumerical|
|data|str|data to send, can only be string right now.|

|Raises|Description |
|---|---|
|InvalidKey|The key is not valid or doesn't have access to this|
|NotFound|*This probably shouldn't be raised*|
|RateLimited|You're being rate limited.|
|ServiceUnavailable|Roblox, as usual, is having some downtime.|

## Example
this example will publish a message with the data "message" to the topic "topicname"
```py
import rblx_opencloud
rblx_opencloud.api_key = "ur-api-key"

#create a MessagingService object with your universe
MessagingService = rblx_opencloud.MessagingService(1)

# publish the message
MessagingService.publish("topicname", "message")
```