# ReleaseGroupMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**release_group** | [**ReleaseGroupMetadataReleaseGroup**](ReleaseGroupMetadataReleaseGroup.md) |  | [optional] 
**tag** | [**TopReleaseGroupsForArtistInnerTag**](TopReleaseGroupsForArtistInnerTag.md) |  | [optional] 
**artist** | [**ReleaseGroupMetadataArtist**](ReleaseGroupMetadataArtist.md) |  | [optional] 
**release** | [**ReleaseGroupMetadataReleaseGroup**](ReleaseGroupMetadataReleaseGroup.md) |  | [optional] 

## Example

```python
from pylbz.models.release_group_metadata import ReleaseGroupMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseGroupMetadata from a JSON string
release_group_metadata_instance = ReleaseGroupMetadata.from_json(json)
# print the JSON string representation of the object
print(ReleaseGroupMetadata.to_json())

# convert the object into a dict
release_group_metadata_dict = release_group_metadata_instance.to_dict()
# create an instance of ReleaseGroupMetadata from a dict
release_group_metadata_from_dict = ReleaseGroupMetadata.from_dict(release_group_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


