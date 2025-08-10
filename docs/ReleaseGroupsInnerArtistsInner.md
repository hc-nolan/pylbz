# ReleaseGroupsInnerArtistsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbid** | **str** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**artist_credit_name** | **str** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**join_phrase** | **str** |  | [optional] 

## Example

```python
from pylbz.models.release_groups_inner_artists_inner import ReleaseGroupsInnerArtistsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseGroupsInnerArtistsInner from a JSON string
release_groups_inner_artists_inner_instance = ReleaseGroupsInnerArtistsInner.from_json(json)
# print the JSON string representation of the object
print(ReleaseGroupsInnerArtistsInner.to_json())

# convert the object into a dict
release_groups_inner_artists_inner_dict = release_groups_inner_artists_inner_instance.to_dict()
# create an instance of ReleaseGroupsInnerArtistsInner from a dict
release_groups_inner_artists_inner_from_dict = ReleaseGroupsInnerArtistsInner.from_dict(release_groups_inner_artists_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


