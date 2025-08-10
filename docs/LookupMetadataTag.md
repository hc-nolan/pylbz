# LookupMetadataTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**List[TopReleaseGroupsForArtistInnerTagArtistInner]**](TopReleaseGroupsForArtistInnerTagArtistInner.md) |  | [optional] 
**recording** | [**List[LookupMetadataTagRecordingInner]**](LookupMetadataTagRecordingInner.md) |  | [optional] 
**release_group** | [**List[TopRecordingsForArtistInnerTagsInner]**](TopRecordingsForArtistInnerTagsInner.md) |  | [optional] 

## Example

```python
from pylbz.models.lookup_metadata_tag import LookupMetadataTag

# TODO update the JSON string below
json = "{}"
# create an instance of LookupMetadataTag from a JSON string
lookup_metadata_tag_instance = LookupMetadataTag.from_json(json)
# print the JSON string representation of the object
print(LookupMetadataTag.to_json())

# convert the object into a dict
lookup_metadata_tag_dict = lookup_metadata_tag_instance.to_dict()
# create an instance of LookupMetadataTag from a dict
lookup_metadata_tag_from_dict = LookupMetadataTag.from_dict(lookup_metadata_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


