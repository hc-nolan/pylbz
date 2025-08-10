# PlaylistExtensionPayloadAdditionalMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**algorithm_metadata** | [**PlaylistExtensionPayloadAdditionalMetadataAlgorithmMetadata**](PlaylistExtensionPayloadAdditionalMetadataAlgorithmMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.playlist_extension_payload_additional_metadata import PlaylistExtensionPayloadAdditionalMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of PlaylistExtensionPayloadAdditionalMetadata from a JSON string
playlist_extension_payload_additional_metadata_instance = PlaylistExtensionPayloadAdditionalMetadata.from_json(json)
# print the JSON string representation of the object
print(PlaylistExtensionPayloadAdditionalMetadata.to_json())

# convert the object into a dict
playlist_extension_payload_additional_metadata_dict = playlist_extension_payload_additional_metadata_instance.to_dict()
# create an instance of PlaylistExtensionPayloadAdditionalMetadata from a dict
playlist_extension_payload_additional_metadata_from_dict = PlaylistExtensionPayloadAdditionalMetadata.from_dict(playlist_extension_payload_additional_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


