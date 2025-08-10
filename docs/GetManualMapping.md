# GetManualMapping


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mapping** | [**GetManualMappingMapping**](GetManualMappingMapping.md) |  | 
**status** | **str** |  | 

## Example

```python
from pylbz.models.get_manual_mapping import GetManualMapping

# TODO update the JSON string below
json = "{}"
# create an instance of GetManualMapping from a JSON string
get_manual_mapping_instance = GetManualMapping.from_json(json)
# print the JSON string representation of the object
print(GetManualMapping.to_json())

# convert the object into a dict
get_manual_mapping_dict = get_manual_mapping_instance.to_dict()
# create an instance of GetManualMapping from a dict
get_manual_mapping_from_dict = GetManualMapping.from_dict(get_manual_mapping_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


