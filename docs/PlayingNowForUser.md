# PlayingNowForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**PlayingNowForUserPayload**](PlayingNowForUserPayload.md) |  | 

## Example

```python
from pylbz.models.playing_now_for_user import PlayingNowForUser

# TODO update the JSON string below
json = "{}"
# create an instance of PlayingNowForUser from a JSON string
playing_now_for_user_instance = PlayingNowForUser.from_json(json)
# print the JSON string representation of the object
print(PlayingNowForUser.to_json())

# convert the object into a dict
playing_now_for_user_dict = playing_now_for_user_instance.to_dict()
# create an instance of PlayingNowForUser from a dict
playing_now_for_user_from_dict = PlayingNowForUser.from_dict(playing_now_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


