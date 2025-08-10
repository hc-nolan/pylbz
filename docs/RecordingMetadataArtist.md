# RecordingMetadataArtist


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_credit_id** | **int** |  | [optional] 
**artists** | [**List[RecordingMetadataArtistArtistsInner]**](RecordingMetadataArtistArtistsInner.md) |  | [optional] 
**name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.recording_metadata_artist import RecordingMetadataArtist

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingMetadataArtist from a JSON string
recording_metadata_artist_instance = RecordingMetadataArtist.from_json(json)
# print the JSON string representation of the object
print(RecordingMetadataArtist.to_json())

# convert the object into a dict
recording_metadata_artist_dict = recording_metadata_artist_instance.to_dict()
# create an instance of RecordingMetadataArtist from a dict
recording_metadata_artist_from_dict = RecordingMetadataArtist.from_dict(recording_metadata_artist_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


