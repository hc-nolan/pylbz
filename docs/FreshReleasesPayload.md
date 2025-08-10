# FreshReleasesPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**releases** | [**List[FreshReleasesPayloadReleasesInner]**](FreshReleasesPayloadReleasesInner.md) |  | 
**total_count** | **int** |  | 

## Example

```python
from pylbz.models.fresh_releases_payload import FreshReleasesPayload

# TODO update the JSON string below
json = "{}"
# create an instance of FreshReleasesPayload from a JSON string
fresh_releases_payload_instance = FreshReleasesPayload.from_json(json)
# print the JSON string representation of the object
print(FreshReleasesPayload.to_json())

# convert the object into a dict
fresh_releases_payload_dict = fresh_releases_payload_instance.to_dict()
# create an instance of FreshReleasesPayload from a dict
fresh_releases_payload_from_dict = FreshReleasesPayload.from_dict(fresh_releases_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


