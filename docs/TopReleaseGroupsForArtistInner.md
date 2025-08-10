# TopReleaseGroupsForArtistInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist** | [**TopReleaseGroupsForArtistInnerArtist**](TopReleaseGroupsForArtistInnerArtist.md) |  | [optional] 
**release** | [**TopReleaseGroupsForArtistInnerRelease**](TopReleaseGroupsForArtistInnerRelease.md) |  | [optional] 
**release_color** | [**TopRecordingsForArtistInnerReleaseColor**](TopRecordingsForArtistInnerReleaseColor.md) |  | [optional] 
**release_group** | [**TopReleaseGroupsForArtistInnerReleaseGroup**](TopReleaseGroupsForArtistInnerReleaseGroup.md) |  | [optional] 
**release_group_mbid** | **str** |  | [optional] 
**tag** | [**TopReleaseGroupsForArtistInnerTag**](TopReleaseGroupsForArtistInnerTag.md) |  | [optional] 
**total_listen_count** | **int** |  | [optional] 
**total_user_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.top_release_groups_for_artist_inner import TopReleaseGroupsForArtistInner

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleaseGroupsForArtistInner from a JSON string
top_release_groups_for_artist_inner_instance = TopReleaseGroupsForArtistInner.from_json(json)
# print the JSON string representation of the object
print(TopReleaseGroupsForArtistInner.to_json())

# convert the object into a dict
top_release_groups_for_artist_inner_dict = top_release_groups_for_artist_inner_instance.to_dict()
# create an instance of TopReleaseGroupsForArtistInner from a dict
top_release_groups_for_artist_inner_from_dict = TopReleaseGroupsForArtistInner.from_dict(top_release_groups_for_artist_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


