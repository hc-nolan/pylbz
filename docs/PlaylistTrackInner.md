# PlaylistTrackInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**album** | **str** |  | [optional] 
**creator** | **str** |  | [optional] 
**duration** | **int** |  | [optional] 
**extension** | [**PlaylistTrackInnerExtension**](PlaylistTrackInnerExtension.md) |  | [optional] 
**identifier** | **List[str]** |  | [optional] 
**title** | **str** |  | [optional] 

## Example

```python
from pylbz.models.playlist_track_inner import PlaylistTrackInner

# TODO update the JSON string below
json = "{}"
# create an instance of PlaylistTrackInner from a JSON string
playlist_track_inner_instance = PlaylistTrackInner.from_json(json)
# print the JSON string representation of the object
print(PlaylistTrackInner.to_json())

# convert the object into a dict
playlist_track_inner_dict = playlist_track_inner_instance.to_dict()
# create an instance of PlaylistTrackInner from a dict
playlist_track_inner_from_dict = PlaylistTrackInner.from_dict(playlist_track_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


