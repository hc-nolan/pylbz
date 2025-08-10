# ArtistMapForUserPayloadArtistMapInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_count** | **int** |  | [optional] 
**artists** | [**List[TopArtistsForUserPayloadArtistsInner]**](TopArtistsForUserPayloadArtistsInner.md) |  | [optional] 
**country** | **str** |  | [optional] 
**listen_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.artist_map_for_user_payload_artist_map_inner import ArtistMapForUserPayloadArtistMapInner

# TODO update the JSON string below
json = "{}"
# create an instance of ArtistMapForUserPayloadArtistMapInner from a JSON string
artist_map_for_user_payload_artist_map_inner_instance = ArtistMapForUserPayloadArtistMapInner.from_json(json)
# print the JSON string representation of the object
print(ArtistMapForUserPayloadArtistMapInner.to_json())

# convert the object into a dict
artist_map_for_user_payload_artist_map_inner_dict = artist_map_for_user_payload_artist_map_inner_instance.to_dict()
# create an instance of ArtistMapForUserPayloadArtistMapInner from a dict
artist_map_for_user_payload_artist_map_inner_from_dict = ArtistMapForUserPayloadArtistMapInner.from_dict(artist_map_for_user_payload_artist_map_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


