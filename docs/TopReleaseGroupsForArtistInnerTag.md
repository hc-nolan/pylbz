# TopReleaseGroupsForArtistInnerTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**List[TopReleaseGroupsForArtistInnerTagArtistInner]**](TopReleaseGroupsForArtistInnerTagArtistInner.md) |  | [optional] 
**release_group** | [**List[TopRecordingsForArtistInnerTagsInner]**](TopRecordingsForArtistInnerTagsInner.md) |  | [optional] 

## Example

```python
from pylbz.models.top_release_groups_for_artist_inner_tag import TopReleaseGroupsForArtistInnerTag

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleaseGroupsForArtistInnerTag from a JSON string
top_release_groups_for_artist_inner_tag_instance = TopReleaseGroupsForArtistInnerTag.from_json(json)
# print the JSON string representation of the object
print(TopReleaseGroupsForArtistInnerTag.to_json())

# convert the object into a dict
top_release_groups_for_artist_inner_tag_dict = top_release_groups_for_artist_inner_tag_instance.to_dict()
# create an instance of TopReleaseGroupsForArtistInnerTag from a dict
top_release_groups_for_artist_inner_tag_from_dict = TopReleaseGroupsForArtistInnerTag.from_dict(top_release_groups_for_artist_inner_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


