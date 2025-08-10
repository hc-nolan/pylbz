# SitewideTopArtistsPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artists** | [**List[TopArtistsForUserPayloadArtistsInner]**](TopArtistsForUserPayloadArtistsInner.md) |  | 
**count** | **int** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**offset** | **int** |  | 
**range** | **str** |  | 
**to_ts** | **int** |  | 
**total_artist_count** | **int** |  | 

## Example

```python
from pylbz.models.sitewide_top_artists_payload import SitewideTopArtistsPayload

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideTopArtistsPayload from a JSON string
sitewide_top_artists_payload_instance = SitewideTopArtistsPayload.from_json(json)
# print the JSON string representation of the object
print(SitewideTopArtistsPayload.to_json())

# convert the object into a dict
sitewide_top_artists_payload_dict = sitewide_top_artists_payload_instance.to_dict()
# create an instance of SitewideTopArtistsPayload from a dict
sitewide_top_artists_payload_from_dict = SitewideTopArtistsPayload.from_dict(sitewide_top_artists_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


