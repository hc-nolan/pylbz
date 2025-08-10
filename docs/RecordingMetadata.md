# RecordingMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**RecordingMetadataArtist**](RecordingMetadataArtist.md) |  | [optional] 
**recording** | [**RecordingMetadataRecording**](RecordingMetadataRecording.md) |  | [optional] 
**tag** | [**RecordingMetadataTag**](RecordingMetadataTag.md) |  | [optional] 

## Example

```python
from pylbz.models.recording_metadata import RecordingMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingMetadata from a JSON string
recording_metadata_instance = RecordingMetadata.from_json(json)
# print the JSON string representation of the object
print(RecordingMetadata.to_json())

# convert the object into a dict
recording_metadata_dict = recording_metadata_instance.to_dict()
# create an instance of RecordingMetadata from a dict
recording_metadata_from_dict = RecordingMetadata.from_dict(recording_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


