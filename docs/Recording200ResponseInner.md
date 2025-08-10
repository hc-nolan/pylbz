# Recording200ResponseInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_mbid** | **str** |  | [optional] 
**total_listen_count** | **int** |  | [optional] 
**total_user_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.recording200_response_inner import Recording200ResponseInner

# TODO update the JSON string below
json = "{}"
# create an instance of Recording200ResponseInner from a JSON string
recording200_response_inner_instance = Recording200ResponseInner.from_json(json)
# print the JSON string representation of the object
print(Recording200ResponseInner.to_json())

# convert the object into a dict
recording200_response_inner_dict = recording200_response_inner_instance.to_dict()
# create an instance of Recording200ResponseInner from a dict
recording200_response_inner_from_dict = Recording200ResponseInner.from_dict(recording200_response_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


