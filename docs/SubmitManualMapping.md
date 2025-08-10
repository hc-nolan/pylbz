# SubmitManualMapping


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_mbid** | **str** |  | [optional] 
**recording_msid** | **str** |  | [optional] 

## Example

```python
from pylbz.models.submit_manual_mapping import SubmitManualMapping

# TODO update the JSON string below
json = "{}"
# create an instance of SubmitManualMapping from a JSON string
submit_manual_mapping_instance = SubmitManualMapping.from_json(json)
# print the JSON string representation of the object
print(SubmitManualMapping.to_json())

# convert the object into a dict
submit_manual_mapping_dict = submit_manual_mapping_instance.to_dict()
# create an instance of SubmitManualMapping from a dict
submit_manual_mapping_from_dict = SubmitManualMapping.from_dict(submit_manual_mapping_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


