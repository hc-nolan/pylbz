# PlayingNowForUserPayloadListensInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**playing_now** | **bool** |  | [optional] 
**track_metadata** | [**TrackMetadata**](TrackMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.playing_now_for_user_payload_listens_inner import PlayingNowForUserPayloadListensInner

# TODO update the JSON string below
json = "{}"
# create an instance of PlayingNowForUserPayloadListensInner from a JSON string
playing_now_for_user_payload_listens_inner_instance = PlayingNowForUserPayloadListensInner.from_json(json)
# print the JSON string representation of the object
print(PlayingNowForUserPayloadListensInner.to_json())

# convert the object into a dict
playing_now_for_user_payload_listens_inner_dict = playing_now_for_user_payload_listens_inner_instance.to_dict()
# create an instance of PlayingNowForUserPayloadListensInner from a dict
playing_now_for_user_payload_listens_inner_from_dict = PlayingNowForUserPayloadListensInner.from_dict(playing_now_for_user_payload_listens_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


