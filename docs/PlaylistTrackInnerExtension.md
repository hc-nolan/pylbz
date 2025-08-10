# PlaylistTrackInnerExtension


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**https___musicbrainz_org_doc_jspftrack** | [**PlaylistTrackInnerExtensionHttpsMusicbrainzOrgDocJspfTrack**](PlaylistTrackInnerExtensionHttpsMusicbrainzOrgDocJspfTrack.md) |  | 

## Example

```python
from pylbz.models.playlist_track_inner_extension import PlaylistTrackInnerExtension

# TODO update the JSON string below
json = "{}"
# create an instance of PlaylistTrackInnerExtension from a JSON string
playlist_track_inner_extension_instance = PlaylistTrackInnerExtension.from_json(json)
# print the JSON string representation of the object
print(PlaylistTrackInnerExtension.to_json())

# convert the object into a dict
playlist_track_inner_extension_dict = playlist_track_inner_extension_instance.to_dict()
# create an instance of PlaylistTrackInnerExtension from a dict
playlist_track_inner_extension_from_dict = PlaylistTrackInnerExtension.from_dict(playlist_track_inner_extension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


