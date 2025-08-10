# TopReleasesForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**offset** | **int** |  | 
**range** | **str** |  | 
**releases** | [**List[TopReleasesForUserPayloadReleasesInner]**](TopReleasesForUserPayloadReleasesInner.md) |  | 
**to_ts** | **int** |  | 
**total_release_count** | **int** |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.top_releases_for_user_payload import TopReleasesForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleasesForUserPayload from a JSON string
top_releases_for_user_payload_instance = TopReleasesForUserPayload.from_json(json)
# print the JSON string representation of the object
print(TopReleasesForUserPayload.to_json())

# convert the object into a dict
top_releases_for_user_payload_dict = top_releases_for_user_payload_instance.to_dict()
# create an instance of TopReleasesForUserPayload from a dict
top_releases_for_user_payload_from_dict = TopReleasesForUserPayload.from_dict(top_releases_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


