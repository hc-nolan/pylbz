# ListenersForArtistPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbid** | **str** |  | 
**artist_name** | **str** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**listeners** | [**List[ListenersForArtistPayloadListenersInner]**](ListenersForArtistPayloadListenersInner.md) |  | 
**stats_range** | **str** |  | 
**to_ts** | **int** |  | 
**total_listen_count** | **int** |  | 
**total_user_count** | **int** |  | 

## Example

```python
from pylbz.models.listeners_for_artist_payload import ListenersForArtistPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ListenersForArtistPayload from a JSON string
listeners_for_artist_payload_instance = ListenersForArtistPayload.from_json(json)
# print the JSON string representation of the object
print(ListenersForArtistPayload.to_json())

# convert the object into a dict
listeners_for_artist_payload_dict = listeners_for_artist_payload_instance.to_dict()
# create an instance of ListenersForArtistPayload from a dict
listeners_for_artist_payload_from_dict = ListenersForArtistPayload.from_dict(listeners_for_artist_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


