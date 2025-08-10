# GetPinsCurrent200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pinned_recording** | [**GetPinsCurrent200ResponsePinnedRecording**](GetPinsCurrent200ResponsePinnedRecording.md) |  | [optional] 
**user_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.get_pins_current200_response import GetPinsCurrent200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetPinsCurrent200Response from a JSON string
get_pins_current200_response_instance = GetPinsCurrent200Response.from_json(json)
# print the JSON string representation of the object
print(GetPinsCurrent200Response.to_json())

# convert the object into a dict
get_pins_current200_response_dict = get_pins_current200_response_instance.to_dict()
# create an instance of GetPinsCurrent200Response from a dict
get_pins_current200_response_from_dict = GetPinsCurrent200Response.from_dict(get_pins_current200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


