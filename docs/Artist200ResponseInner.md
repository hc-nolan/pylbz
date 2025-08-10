# Artist200ResponseInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbid** | **str** |  | [optional] 
**total_listen_count** | **int** |  | [optional] 
**total_user_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.artist200_response_inner import Artist200ResponseInner

# TODO update the JSON string below
json = "{}"
# create an instance of Artist200ResponseInner from a JSON string
artist200_response_inner_instance = Artist200ResponseInner.from_json(json)
# print the JSON string representation of the object
print(Artist200ResponseInner.to_json())

# convert the object into a dict
artist200_response_inner_dict = artist200_response_inner_instance.to_dict()
# create an instance of Artist200ResponseInner from a dict
artist200_response_inner_from_dict = Artist200ResponseInner.from_dict(artist200_response_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


