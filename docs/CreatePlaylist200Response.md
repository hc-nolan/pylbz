# CreatePlaylist200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**playlist_mbid** | **str** |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from pylbz.models.create_playlist200_response import CreatePlaylist200Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePlaylist200Response from a JSON string
create_playlist200_response_instance = CreatePlaylist200Response.from_json(json)
# print the JSON string representation of the object
print(CreatePlaylist200Response.to_json())

# convert the object into a dict
create_playlist200_response_dict = create_playlist200_response_instance.to_dict()
# create an instance of CreatePlaylist200Response from a dict
create_playlist200_response_from_dict = CreatePlaylist200Response.from_dict(create_playlist200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


