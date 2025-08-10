# ArtistRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbids** | **List[str]** |  | 

## Example

```python
from pylbz.models.artist_request import ArtistRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ArtistRequest from a JSON string
artist_request_instance = ArtistRequest.from_json(json)
# print the JSON string representation of the object
print(ArtistRequest.to_json())

# convert the object into a dict
artist_request_dict = artist_request_instance.to_dict()
# create an instance of ArtistRequest from a dict
artist_request_from_dict = ArtistRequest.from_dict(artist_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


