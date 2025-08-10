# Pin200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pinned_recording** | [**Pin200ResponsePinnedRecording**](Pin200ResponsePinnedRecording.md) |  | [optional] 

## Example

```python
from pylbz.models.pin200_response import Pin200Response

# TODO update the JSON string below
json = "{}"
# create an instance of Pin200Response from a JSON string
pin200_response_instance = Pin200Response.from_json(json)
# print the JSON string representation of the object
print(Pin200Response.to_json())

# convert the object into a dict
pin200_response_dict = pin200_response_instance.to_dict()
# create an instance of Pin200Response from a dict
pin200_response_from_dict = Pin200Response.from_dict(pin200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


