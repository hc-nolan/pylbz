# TopReleaseGroupsForArtistInnerRelease


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**rels** | [**List[Rels]**](Rels.md) |  | [optional] 
**var_date** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.top_release_groups_for_artist_inner_release import TopReleaseGroupsForArtistInnerRelease

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleaseGroupsForArtistInnerRelease from a JSON string
top_release_groups_for_artist_inner_release_instance = TopReleaseGroupsForArtistInnerRelease.from_json(json)
# print the JSON string representation of the object
print(TopReleaseGroupsForArtistInnerRelease.to_json())

# convert the object into a dict
top_release_groups_for_artist_inner_release_dict = top_release_groups_for_artist_inner_release_instance.to_dict()
# create an instance of TopReleaseGroupsForArtistInnerRelease from a dict
top_release_groups_for_artist_inner_release_from_dict = TopReleaseGroupsForArtistInnerRelease.from_dict(top_release_groups_for_artist_inner_release_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


