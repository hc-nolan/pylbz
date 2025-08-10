# TopRecordingsForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**offset** | **int** |  | 
**range** | **str** |  | 
**recordings** | [**List[TopRecordingsForUserPayloadRecordingsInner]**](TopRecordingsForUserPayloadRecordingsInner.md) |  | 
**to_ts** | **int** |  | 
**total_recording_count** | **int** |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.top_recordings_for_user_payload import TopRecordingsForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of TopRecordingsForUserPayload from a JSON string
top_recordings_for_user_payload_instance = TopRecordingsForUserPayload.from_json(json)
# print the JSON string representation of the object
print(TopRecordingsForUserPayload.to_json())

# convert the object into a dict
top_recordings_for_user_payload_dict = top_recordings_for_user_payload_instance.to_dict()
# create an instance of TopRecordingsForUserPayload from a dict
top_recordings_for_user_payload_from_dict = TopRecordingsForUserPayload.from_dict(top_recordings_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


