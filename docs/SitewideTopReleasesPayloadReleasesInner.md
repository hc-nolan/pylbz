# SitewideTopReleasesPayloadReleasesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artists** | **str** |  | [optional] 
**artist_mbids** | **List[str]** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.sitewide_top_releases_payload_releases_inner import SitewideTopReleasesPayloadReleasesInner

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideTopReleasesPayloadReleasesInner from a JSON string
sitewide_top_releases_payload_releases_inner_instance = SitewideTopReleasesPayloadReleasesInner.from_json(json)
# print the JSON string representation of the object
print(SitewideTopReleasesPayloadReleasesInner.to_json())

# convert the object into a dict
sitewide_top_releases_payload_releases_inner_dict = sitewide_top_releases_payload_releases_inner_instance.to_dict()
# create an instance of SitewideTopReleasesPayloadReleasesInner from a dict
sitewide_top_releases_payload_releases_inner_from_dict = SitewideTopReleasesPayloadReleasesInner.from_dict(sitewide_top_releases_payload_releases_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


