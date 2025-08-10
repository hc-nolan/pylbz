# TopArtistsForUserPayload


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
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.top_artists_for_user_payload import TopArtistsForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of TopArtistsForUserPayload from a JSON string
top_artists_for_user_payload_instance = TopArtistsForUserPayload.from_json(json)
# print the JSON string representation of the object
print(TopArtistsForUserPayload.to_json())

# convert the object into a dict
top_artists_for_user_payload_dict = top_artists_for_user_payload_instance.to_dict()
# create an instance of TopArtistsForUserPayload from a dict
top_artists_for_user_payload_from_dict = TopArtistsForUserPayload.from_dict(top_artists_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


