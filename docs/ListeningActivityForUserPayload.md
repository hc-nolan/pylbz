# ListeningActivityForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**listening_activity** | [**List[ListeningActivityForUserPayloadListeningActivityInner]**](ListeningActivityForUserPayloadListeningActivityInner.md) |  | 
**range** | **str** |  | 
**to_ts** | **int** |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.listening_activity_for_user_payload import ListeningActivityForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ListeningActivityForUserPayload from a JSON string
listening_activity_for_user_payload_instance = ListeningActivityForUserPayload.from_json(json)
# print the JSON string representation of the object
print(ListeningActivityForUserPayload.to_json())

# convert the object into a dict
listening_activity_for_user_payload_dict = listening_activity_for_user_payload_instance.to_dict()
# create an instance of ListeningActivityForUserPayload from a dict
listening_activity_for_user_payload_from_dict = ListeningActivityForUserPayload.from_dict(listening_activity_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


