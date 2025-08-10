# FreshReleasesPayloadReleasesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_credit_name** | **str** |  | [optional] 
**artist_mbids** | **List[str]** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**release_date** | **str** |  | [optional] 
**release_group_mbid** | **str** |  | [optional] 
**release_group_primary_type** | **str** |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 
**release_tags** | **List[Dict[str, str]]** |  | [optional] 

## Example

```python
from pylbz.models.fresh_releases_payload_releases_inner import FreshReleasesPayloadReleasesInner

# TODO update the JSON string below
json = "{}"
# create an instance of FreshReleasesPayloadReleasesInner from a JSON string
fresh_releases_payload_releases_inner_instance = FreshReleasesPayloadReleasesInner.from_json(json)
# print the JSON string representation of the object
print(FreshReleasesPayloadReleasesInner.to_json())

# convert the object into a dict
fresh_releases_payload_releases_inner_dict = fresh_releases_payload_releases_inner_instance.to_dict()
# create an instance of FreshReleasesPayloadReleasesInner from a dict
fresh_releases_payload_releases_inner_from_dict = FreshReleasesPayloadReleasesInner.from_dict(fresh_releases_payload_releases_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


