# Playlists


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**playlist_count** | **int** |  | [optional] 
**playlists** | [**List[CreatePlaylistRequest]**](CreatePlaylistRequest.md) |  | [optional] 

## Example

```python
from pylbz.models.playlists import Playlists

# TODO update the JSON string below
json = "{}"
# create an instance of Playlists from a JSON string
playlists_instance = Playlists.from_json(json)
# print the JSON string representation of the object
print(Playlists.to_json())

# convert the object into a dict
playlists_dict = playlists_instance.to_dict()
# create an instance of Playlists from a dict
playlists_from_dict = Playlists.from_dict(playlists_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


