# SitewideTopReleasesPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**offset** | **int** |  | 
**range** | **str** |  | 
**releases** | [**List[SitewideTopReleasesPayloadReleasesInner]**](SitewideTopReleasesPayloadReleasesInner.md) |  | 
**to_ts** | **int** |  | 
**total_release_count** | **int** |  | 

## Example

```python
from pylbz.models.sitewide_top_releases_payload import SitewideTopReleasesPayload

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideTopReleasesPayload from a JSON string
sitewide_top_releases_payload_instance = SitewideTopReleasesPayload.from_json(json)
# print the JSON string representation of the object
print(SitewideTopReleasesPayload.to_json())

# convert the object into a dict
sitewide_top_releases_payload_dict = sitewide_top_releases_payload_instance.to_dict()
# create an instance of SitewideTopReleasesPayload from a dict
sitewide_top_releases_payload_from_dict = SitewideTopReleasesPayload.from_dict(sitewide_top_releases_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


