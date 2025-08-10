# CreatePlaylistRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**playlist** | [**Playlist**](Playlist.md) |  | [optional] 

## Example

```python
from pylbz.models.create_playlist_request import CreatePlaylistRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePlaylistRequest from a JSON string
create_playlist_request_instance = CreatePlaylistRequest.from_json(json)
# print the JSON string representation of the object
print(CreatePlaylistRequest.to_json())

# convert the object into a dict
create_playlist_request_dict = create_playlist_request_instance.to_dict()
# create an instance of CreatePlaylistRequest from a dict
create_playlist_request_from_dict = CreatePlaylistRequest.from_dict(create_playlist_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


