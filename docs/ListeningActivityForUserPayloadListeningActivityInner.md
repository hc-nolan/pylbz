# ListeningActivityForUserPayloadListeningActivityInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_ts** | **int** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**time_range** | **str** |  | [optional] 
**to_ts** | **int** |  | [optional] 

## Example

```python
from pylbz.models.listening_activity_for_user_payload_listening_activity_inner import ListeningActivityForUserPayloadListeningActivityInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListeningActivityForUserPayloadListeningActivityInner from a JSON string
listening_activity_for_user_payload_listening_activity_inner_instance = ListeningActivityForUserPayloadListeningActivityInner.from_json(json)
# print the JSON string representation of the object
print(ListeningActivityForUserPayloadListeningActivityInner.to_json())

# convert the object into a dict
listening_activity_for_user_payload_listening_activity_inner_dict = listening_activity_for_user_payload_listening_activity_inner_instance.to_dict()
# create an instance of ListeningActivityForUserPayloadListeningActivityInner from a dict
listening_activity_for_user_payload_listening_activity_inner_from_dict = ListeningActivityForUserPayloadListeningActivityInner.from_dict(listening_activity_for_user_payload_listening_activity_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


