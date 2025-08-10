# ListenersForArtist


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**ListenersForArtistPayload**](ListenersForArtistPayload.md) |  | 

## Example

```python
from pylbz.models.listeners_for_artist import ListenersForArtist

# TODO update the JSON string below
json = "{}"
# create an instance of ListenersForArtist from a JSON string
listeners_for_artist_instance = ListenersForArtist.from_json(json)
# print the JSON string representation of the object
print(ListenersForArtist.to_json())

# convert the object into a dict
listeners_for_artist_dict = listeners_for_artist_instance.to_dict()
# create an instance of ListenersForArtist from a dict
listeners_for_artist_from_dict = ListenersForArtist.from_dict(listeners_for_artist_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


