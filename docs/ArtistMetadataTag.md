# ArtistMetadataTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**List[TopReleaseGroupsForArtistInnerTagArtistInner]**](TopReleaseGroupsForArtistInnerTagArtistInner.md) |  | 

## Example

```python
from pylbz.models.artist_metadata_tag import ArtistMetadataTag

# TODO update the JSON string below
json = "{}"
# create an instance of ArtistMetadataTag from a JSON string
artist_metadata_tag_instance = ArtistMetadataTag.from_json(json)
# print the JSON string representation of the object
print(ArtistMetadataTag.to_json())

# convert the object into a dict
artist_metadata_tag_dict = artist_metadata_tag_instance.to_dict()
# create an instance of ArtistMetadataTag from a dict
artist_metadata_tag_from_dict = ArtistMetadataTag.from_dict(artist_metadata_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


