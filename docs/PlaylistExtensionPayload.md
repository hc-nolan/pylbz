# PlaylistExtensionPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_for** | **str** |  | [optional] 
**creator** | **str** |  | [optional] 
**collaborators** | **List[str]** |  | [optional] 
**copied_from** | **str** |  | [optional] 
**copied_from_deleted** | **bool** |  | [optional] 
**public** | **bool** |  | [optional] 
**last_modified_at** | **str** |  | [optional] 
**additional_metadata** | [**PlaylistExtensionPayloadAdditionalMetadata**](PlaylistExtensionPayloadAdditionalMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.playlist_extension_payload import PlaylistExtensionPayload

# TODO update the JSON string below
json = "{}"
# create an instance of PlaylistExtensionPayload from a JSON string
playlist_extension_payload_instance = PlaylistExtensionPayload.from_json(json)
# print the JSON string representation of the object
print(PlaylistExtensionPayload.to_json())

# convert the object into a dict
playlist_extension_payload_dict = playlist_extension_payload_instance.to_dict()
# create an instance of PlaylistExtensionPayload from a dict
playlist_extension_payload_from_dict = PlaylistExtensionPayload.from_dict(playlist_extension_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


