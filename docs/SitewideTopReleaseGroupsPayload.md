# SitewideTopReleaseGroupsPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**offset** | **int** |  | 
**range** | **str** |  | 
**release_groups** | [**List[ReleaseGroupsInner]**](ReleaseGroupsInner.md) |  | 
**to_ts** | **int** |  | 
**total_release_group_count** | **int** |  | 

## Example

```python
from pylbz.models.sitewide_top_release_groups_payload import SitewideTopReleaseGroupsPayload

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideTopReleaseGroupsPayload from a JSON string
sitewide_top_release_groups_payload_instance = SitewideTopReleaseGroupsPayload.from_json(json)
# print the JSON string representation of the object
print(SitewideTopReleaseGroupsPayload.to_json())

# convert the object into a dict
sitewide_top_release_groups_payload_dict = sitewide_top_release_groups_payload_instance.to_dict()
# create an instance of SitewideTopReleaseGroupsPayload from a dict
sitewide_top_release_groups_payload_from_dict = SitewideTopReleaseGroupsPayload.from_dict(sitewide_top_release_groups_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


