# ListensForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | [optional] 
**latest_listen_ts** | **int** |  | [optional] 
**listens** | [**List[ListensForUserPayloadListensInner]**](ListensForUserPayloadListensInner.md) |  | [optional] 
**oldest_listen_ts** | **int** |  | [optional] 
**user_id** | **str** |  | [optional] 

## Example

```python
from pylbz.models.listens_for_user_payload import ListensForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ListensForUserPayload from a JSON string
listens_for_user_payload_instance = ListensForUserPayload.from_json(json)
# print the JSON string representation of the object
print(ListensForUserPayload.to_json())

# convert the object into a dict
listens_for_user_payload_dict = listens_for_user_payload_instance.to_dict()
# create an instance of ListensForUserPayload from a dict
listens_for_user_payload_from_dict = ListensForUserPayload.from_dict(listens_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


