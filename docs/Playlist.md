# Playlist


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**album** | **str** |  | [optional] 
**annotation** | **str** |  | [optional] 
**creator** | **str** |  | [optional] 
**var_date** | **str** |  | [optional] 
**duration** | **int** |  | [optional] 
**extension** | [**PlaylistExtension**](PlaylistExtension.md) |  | [optional] 
**identifier** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**track** | [**List[PlaylistTrackInner]**](PlaylistTrackInner.md) |  | [optional] 

## Example

```python
from pylbz.models.playlist import Playlist

# TODO update the JSON string below
json = "{}"
# create an instance of Playlist from a JSON string
playlist_instance = Playlist.from_json(json)
# print the JSON string representation of the object
print(Playlist.to_json())

# convert the object into a dict
playlist_dict = playlist_instance.to_dict()
# create an instance of Playlist from a dict
playlist_from_dict = Playlist.from_dict(playlist_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


