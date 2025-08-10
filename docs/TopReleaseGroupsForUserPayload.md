# TopReleaseGroupsForUserPayload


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
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.top_release_groups_for_user_payload import TopReleaseGroupsForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleaseGroupsForUserPayload from a JSON string
top_release_groups_for_user_payload_instance = TopReleaseGroupsForUserPayload.from_json(json)
# print the JSON string representation of the object
print(TopReleaseGroupsForUserPayload.to_json())

# convert the object into a dict
top_release_groups_for_user_payload_dict = top_release_groups_for_user_payload_instance.to_dict()
# create an instance of TopReleaseGroupsForUserPayload from a dict
top_release_groups_for_user_payload_from_dict = TopReleaseGroupsForUserPayload.from_dict(top_release_groups_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


