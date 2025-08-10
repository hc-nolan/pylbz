# PlaylistExtension


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**https___musicbrainz_org_doc_jspfplaylist** | [**PlaylistExtensionPayload**](PlaylistExtensionPayload.md) |  | [optional] 

## Example

```python
from pylbz.models.playlist_extension import PlaylistExtension

# TODO update the JSON string below
json = "{}"
# create an instance of PlaylistExtension from a JSON string
playlist_extension_instance = PlaylistExtension.from_json(json)
# print the JSON string representation of the object
print(PlaylistExtension.to_json())

# convert the object into a dict
playlist_extension_dict = playlist_extension_instance.to_dict()
# create an instance of PlaylistExtension from a dict
playlist_extension_from_dict = PlaylistExtension.from_dict(playlist_extension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


