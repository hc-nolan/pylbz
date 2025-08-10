# ReleaseGroupRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**release_group_mbids** | **List[str]** |  | 

## Example

```python
from pylbz.models.release_group_request import ReleaseGroupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseGroupRequest from a JSON string
release_group_request_instance = ReleaseGroupRequest.from_json(json)
# print the JSON string representation of the object
print(ReleaseGroupRequest.to_json())

# convert the object into a dict
release_group_request_dict = release_group_request_instance.to_dict()
# create an instance of ReleaseGroupRequest from a dict
release_group_request_from_dict = ReleaseGroupRequest.from_dict(release_group_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


