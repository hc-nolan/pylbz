# TopReleaseGroupsForArtistInnerReleaseGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**var_date** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**rels** | [**List[Rels]**](Rels.md) |  | [optional] 

## Example

```python
from pylbz.models.top_release_groups_for_artist_inner_release_group import TopReleaseGroupsForArtistInnerReleaseGroup

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleaseGroupsForArtistInnerReleaseGroup from a JSON string
top_release_groups_for_artist_inner_release_group_instance = TopReleaseGroupsForArtistInnerReleaseGroup.from_json(json)
# print the JSON string representation of the object
print(TopReleaseGroupsForArtistInnerReleaseGroup.to_json())

# convert the object into a dict
top_release_groups_for_artist_inner_release_group_dict = top_release_groups_for_artist_inner_release_group_instance.to_dict()
# create an instance of TopReleaseGroupsForArtistInnerReleaseGroup from a dict
top_release_groups_for_artist_inner_release_group_from_dict = TopReleaseGroupsForArtistInnerReleaseGroup.from_dict(top_release_groups_for_artist_inner_release_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


