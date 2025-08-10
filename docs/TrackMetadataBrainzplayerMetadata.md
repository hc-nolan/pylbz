# TrackMetadataBrainzplayerMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_name** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 
**track_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.track_metadata_brainzplayer_metadata import TrackMetadataBrainzplayerMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of TrackMetadataBrainzplayerMetadata from a JSON string
track_metadata_brainzplayer_metadata_instance = TrackMetadataBrainzplayerMetadata.from_json(json)
# print the JSON string representation of the object
print(TrackMetadataBrainzplayerMetadata.to_json())

# convert the object into a dict
track_metadata_brainzplayer_metadata_dict = track_metadata_brainzplayer_metadata_instance.to_dict()
# create an instance of TrackMetadataBrainzplayerMetadata from a dict
track_metadata_brainzplayer_metadata_from_dict = TrackMetadataBrainzplayerMetadata.from_dict(track_metadata_brainzplayer_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


