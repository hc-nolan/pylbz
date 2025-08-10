# ReleaseGroupMetadataReleaseGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**var_date** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**rels** | **List[Dict[str, str]]** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.release_group_metadata_release_group import ReleaseGroupMetadataReleaseGroup

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseGroupMetadataReleaseGroup from a JSON string
release_group_metadata_release_group_instance = ReleaseGroupMetadataReleaseGroup.from_json(json)
# print the JSON string representation of the object
print(ReleaseGroupMetadataReleaseGroup.to_json())

# convert the object into a dict
release_group_metadata_release_group_dict = release_group_metadata_release_group_instance.to_dict()
# create an instance of ReleaseGroupMetadataReleaseGroup from a dict
release_group_metadata_release_group_from_dict = ReleaseGroupMetadataReleaseGroup.from_dict(release_group_metadata_release_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


