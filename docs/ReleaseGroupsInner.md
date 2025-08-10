# ReleaseGroupsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artists** | [**List[ReleaseGroupsInnerArtistsInner]**](ReleaseGroupsInnerArtistsInner.md) |  | [optional] 
**artist_mbids** | **List[str]** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**release_group_mbid** | **str** |  | [optional] 
**release_group_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.release_groups_inner import ReleaseGroupsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseGroupsInner from a JSON string
release_groups_inner_instance = ReleaseGroupsInner.from_json(json)
# print the JSON string representation of the object
print(ReleaseGroupsInner.to_json())

# convert the object into a dict
release_groups_inner_dict = release_groups_inner_instance.to_dict()
# create an instance of ReleaseGroupsInner from a dict
release_groups_inner_from_dict = ReleaseGroupsInner.from_dict(release_groups_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


