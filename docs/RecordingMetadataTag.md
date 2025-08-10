# RecordingMetadataTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**List[TopReleaseGroupsForArtistInnerTagArtistInner]**](TopReleaseGroupsForArtistInnerTagArtistInner.md) |  | [optional] 
**recording** | [**List[TopRecordingsForArtistInnerTagsInner]**](TopRecordingsForArtistInnerTagsInner.md) |  | [optional] 
**release_group** | [**List[TopRecordingsForArtistInnerTagsInner]**](TopRecordingsForArtistInnerTagsInner.md) |  | [optional] 

## Example

```python
from pylbz.models.recording_metadata_tag import RecordingMetadataTag

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingMetadataTag from a JSON string
recording_metadata_tag_instance = RecordingMetadataTag.from_json(json)
# print the JSON string representation of the object
print(RecordingMetadataTag.to_json())

# convert the object into a dict
recording_metadata_tag_dict = recording_metadata_tag_instance.to_dict()
# create an instance of RecordingMetadataTag from a dict
recording_metadata_tag_from_dict = RecordingMetadataTag.from_dict(recording_metadata_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


