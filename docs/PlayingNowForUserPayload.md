# PlayingNowForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**listens** | [**List[PlayingNowForUserPayloadListensInner]**](PlayingNowForUserPayloadListensInner.md) |  | 
**playing_now** | **bool** |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.playing_now_for_user_payload import PlayingNowForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of PlayingNowForUserPayload from a JSON string
playing_now_for_user_payload_instance = PlayingNowForUserPayload.from_json(json)
# print the JSON string representation of the object
print(PlayingNowForUserPayload.to_json())

# convert the object into a dict
playing_now_for_user_payload_dict = playing_now_for_user_payload_instance.to_dict()
# create an instance of PlayingNowForUserPayload from a dict
playing_now_for_user_payload_from_dict = PlayingNowForUserPayload.from_dict(playing_now_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


