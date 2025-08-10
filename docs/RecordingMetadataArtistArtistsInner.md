# RecordingMetadataArtistArtistsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**area** | **str** |  | [optional] 
**artist_mbid** | **str** |  | [optional] 
**begin_year** | **int** |  | [optional] 
**join_phrase** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**rels** | [**Rels1**](Rels1.md) |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.recording_metadata_artist_artists_inner import RecordingMetadataArtistArtistsInner

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingMetadataArtistArtistsInner from a JSON string
recording_metadata_artist_artists_inner_instance = RecordingMetadataArtistArtistsInner.from_json(json)
# print the JSON string representation of the object
print(RecordingMetadataArtistArtistsInner.to_json())

# convert the object into a dict
recording_metadata_artist_artists_inner_dict = recording_metadata_artist_artists_inner_instance.to_dict()
# create an instance of RecordingMetadataArtistArtistsInner from a dict
recording_metadata_artist_artists_inner_from_dict = RecordingMetadataArtistArtistsInner.from_dict(recording_metadata_artist_artists_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


