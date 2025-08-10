# ListensForUserPayloadListensInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inserted_at** | **int** |  | [optional] 
**listened_at** | **int** |  | [optional] 
**recording_msid** | **str** |  | [optional] 
**track_metadata** | [**TrackMetadata**](TrackMetadata.md) |  | [optional] 
**user_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.listens_for_user_payload_listens_inner import ListensForUserPayloadListensInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListensForUserPayloadListensInner from a JSON string
listens_for_user_payload_listens_inner_instance = ListensForUserPayloadListensInner.from_json(json)
# print the JSON string representation of the object
print(ListensForUserPayloadListensInner.to_json())

# convert the object into a dict
listens_for_user_payload_listens_inner_dict = listens_for_user_payload_listens_inner_instance.to_dict()
# create an instance of ListensForUserPayloadListensInner from a dict
listens_for_user_payload_listens_inner_from_dict = ListensForUserPayloadListensInner.from_dict(listens_for_user_payload_listens_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


