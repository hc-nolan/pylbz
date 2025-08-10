# SitewideArtistMapPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_map** | [**List[ArtistMapForUserPayloadArtistMapInner]**](ArtistMapForUserPayloadArtistMapInner.md) |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**stats_range** | **str** |  | [optional] 
**to_ts** | **int** |  | 

## Example

```python
from pylbz.models.sitewide_artist_map_payload import SitewideArtistMapPayload

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideArtistMapPayload from a JSON string
sitewide_artist_map_payload_instance = SitewideArtistMapPayload.from_json(json)
# print the JSON string representation of the object
print(SitewideArtistMapPayload.to_json())

# convert the object into a dict
sitewide_artist_map_payload_dict = sitewide_artist_map_payload_instance.to_dict()
# create an instance of SitewideArtistMapPayload from a dict
sitewide_artist_map_payload_from_dict = SitewideArtistMapPayload.from_dict(sitewide_artist_map_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


