# ListenersForReleaseGroupPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbids** | **List[str]** |  | 
**artist_name** | **str** |  | 
**caa_id** | **int** |  | 
**caa_release_mbid** | **str** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**listeners** | [**List[ListenersForArtistPayloadListenersInner]**](ListenersForArtistPayloadListenersInner.md) |  | 
**release_group_mbid** | **str** |  | 
**release_group_name** | **str** |  | 
**stats_range** | **str** |  | 
**to_ts** | **int** |  | 
**total_listen_count** | **int** |  | 
**total_user_count** | **int** |  | 

## Example

```python
from pylbz.models.listeners_for_release_group_payload import ListenersForReleaseGroupPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ListenersForReleaseGroupPayload from a JSON string
listeners_for_release_group_payload_instance = ListenersForReleaseGroupPayload.from_json(json)
# print the JSON string representation of the object
print(ListenersForReleaseGroupPayload.to_json())

# convert the object into a dict
listeners_for_release_group_payload_dict = listeners_for_release_group_payload_instance.to_dict()
# create an instance of ListenersForReleaseGroupPayload from a dict
listeners_for_release_group_payload_from_dict = ListenersForReleaseGroupPayload.from_dict(listeners_for_release_group_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


