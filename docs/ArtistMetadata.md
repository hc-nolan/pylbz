# ArtistMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**area** | **str** |  | [optional] 
**artist_mbid** | **str** |  | [optional] 
**begin_year** | **int** |  | [optional] 
**gender** | **str** |  | [optional] 
**mbid** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**rels** | [**Rels1**](Rels1.md) |  | [optional] 
**tag** | [**ArtistMetadataTag**](ArtistMetadataTag.md) |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.artist_metadata import ArtistMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of ArtistMetadata from a JSON string
artist_metadata_instance = ArtistMetadata.from_json(json)
# print the JSON string representation of the object
print(ArtistMetadata.to_json())

# convert the object into a dict
artist_metadata_dict = artist_metadata_instance.to_dict()
# create an instance of ArtistMetadata from a dict
artist_metadata_from_dict = ArtistMetadata.from_dict(artist_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


