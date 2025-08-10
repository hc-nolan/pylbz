# ReleaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**release_mbids** | **List[str]** |  | 

## Example

```python
from pylbz.models.release_request import ReleaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseRequest from a JSON string
release_request_instance = ReleaseRequest.from_json(json)
# print the JSON string representation of the object
print(ReleaseRequest.to_json())

# convert the object into a dict
release_request_dict = release_request_instance.to_dict()
# create an instance of ReleaseRequest from a dict
release_request_from_dict = ReleaseRequest.from_dict(release_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


