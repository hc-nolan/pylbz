# GetManualMappingMapping


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **str** |  | 
**recording_mbid** | **str** |  | 
**recording_msid** | **str** |  | 
**user_id** | **int** |  | 

## Example

```python
from pylbz.models.get_manual_mapping_mapping import GetManualMappingMapping

# TODO update the JSON string below
json = "{}"
# create an instance of GetManualMappingMapping from a JSON string
get_manual_mapping_mapping_instance = GetManualMappingMapping.from_json(json)
# print the JSON string representation of the object
print(GetManualMappingMapping.to_json())

# convert the object into a dict
get_manual_mapping_mapping_dict = get_manual_mapping_mapping_instance.to_dict()
# create an instance of GetManualMappingMapping from a dict
get_manual_mapping_mapping_from_dict = GetManualMappingMapping.from_dict(get_manual_mapping_mapping_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


