# LookupMetadataRelease


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**album_artist_name** | **str** |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**mbid** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**release_group_mbid** | **str** |  | [optional] 
**year** | **int** |  | [optional] 

## Example

```python
from pylbz.models.lookup_metadata_release import LookupMetadataRelease

# TODO update the JSON string below
json = "{}"
# create an instance of LookupMetadataRelease from a JSON string
lookup_metadata_release_instance = LookupMetadataRelease.from_json(json)
# print the JSON string representation of the object
print(LookupMetadataRelease.to_json())

# convert the object into a dict
lookup_metadata_release_dict = lookup_metadata_release_instance.to_dict()
# create an instance of LookupMetadataRelease from a dict
lookup_metadata_release_from_dict = LookupMetadataRelease.from_dict(lookup_metadata_release_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


