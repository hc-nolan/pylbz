# GetPins


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**offset** | **int** |  | 
**pinned_recordings** | [**List[GetPinsPinnedRecordingsInner]**](GetPinsPinnedRecordingsInner.md) |  | 
**total_count** | **int** |  | [optional] 
**user_name** | **str** |  | 

## Example

```python
from pylbz.models.get_pins import GetPins

# TODO update the JSON string below
json = "{}"
# create an instance of GetPins from a JSON string
get_pins_instance = GetPins.from_json(json)
# print the JSON string representation of the object
print(GetPins.to_json())

# convert the object into a dict
get_pins_dict = get_pins_instance.to_dict()
# create an instance of GetPins from a dict
get_pins_from_dict = GetPins.from_dict(get_pins_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


