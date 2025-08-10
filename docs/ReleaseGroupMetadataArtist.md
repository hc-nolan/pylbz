# ReleaseGroupMetadataArtist


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_credit_id** | **int** |  | [optional] 
**artists** | [**List[ReleaseGroupMetadataArtistArtistsInner]**](ReleaseGroupMetadataArtistArtistsInner.md) |  | [optional] 
**name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.release_group_metadata_artist import ReleaseGroupMetadataArtist

# TODO update the JSON string below
json = "{}"
# create an instance of ReleaseGroupMetadataArtist from a JSON string
release_group_metadata_artist_instance = ReleaseGroupMetadataArtist.from_json(json)
# print the JSON string representation of the object
print(ReleaseGroupMetadataArtist.to_json())

# convert the object into a dict
release_group_metadata_artist_dict = release_group_metadata_artist_instance.to_dict()
# create an instance of ReleaseGroupMetadataArtist from a dict
release_group_metadata_artist_from_dict = ReleaseGroupMetadataArtist.from_dict(release_group_metadata_artist_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


