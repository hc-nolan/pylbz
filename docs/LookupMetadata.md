# LookupMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**RecordingMetadataArtist**](RecordingMetadataArtist.md) |  | [optional] 
**recording** | [**LookupMetadataRecording**](LookupMetadataRecording.md) |  | [optional] 
**release** | [**LookupMetadataRelease**](LookupMetadataRelease.md) |  | [optional] 
**tag** | [**LookupMetadataTag**](LookupMetadataTag.md) |  | [optional] 

## Example

```python
from pylbz.models.lookup_metadata import LookupMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of LookupMetadata from a JSON string
lookup_metadata_instance = LookupMetadata.from_json(json)
# print the JSON string representation of the object
print(LookupMetadata.to_json())

# convert the object into a dict
lookup_metadata_dict = lookup_metadata_instance.to_dict()
# create an instance of LookupMetadata from a dict
lookup_metadata_from_dict = LookupMetadata.from_dict(lookup_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


