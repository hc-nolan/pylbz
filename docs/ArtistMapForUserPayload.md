# ArtistMapForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_map** | [**List[ArtistMapForUserPayloadArtistMapInner]**](ArtistMapForUserPayloadArtistMapInner.md) |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**range** | **str** |  | 
**to_ts** | **int** |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.artist_map_for_user_payload import ArtistMapForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ArtistMapForUserPayload from a JSON string
artist_map_for_user_payload_instance = ArtistMapForUserPayload.from_json(json)
# print the JSON string representation of the object
print(ArtistMapForUserPayload.to_json())

# convert the object into a dict
artist_map_for_user_payload_dict = artist_map_for_user_payload_instance.to_dict()
# create an instance of ArtistMapForUserPayload from a dict
artist_map_for_user_payload_from_dict = ArtistMapForUserPayload.from_dict(artist_map_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


