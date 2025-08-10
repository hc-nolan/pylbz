# GetDumpInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**timestamp** | **str** |  | 

## Example

```python
from pylbz.models.get_dump_info import GetDumpInfo

# TODO update the JSON string below
json = "{}"
# create an instance of GetDumpInfo from a JSON string
get_dump_info_instance = GetDumpInfo.from_json(json)
# print the JSON string representation of the object
print(GetDumpInfo.to_json())

# convert the object into a dict
get_dump_info_dict = get_dump_info_instance.to_dict()
# create an instance of GetDumpInfo from a dict
get_dump_info_from_dict = GetDumpInfo.from_dict(get_dump_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


