# Release200ResponseInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**release_mbid** | **str** |  | [optional] 
**total_listen_count** | **int** |  | [optional] 
**total_user_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.release200_response_inner import Release200ResponseInner

# TODO update the JSON string below
json = "{}"
# create an instance of Release200ResponseInner from a JSON string
release200_response_inner_instance = Release200ResponseInner.from_json(json)
# print the JSON string representation of the object
print(Release200ResponseInner.to_json())

# convert the object into a dict
release200_response_inner_dict = release200_response_inner_instance.to_dict()
# create an instance of Release200ResponseInner from a dict
release200_response_inner_from_dict = Release200ResponseInner.from_dict(release200_response_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


