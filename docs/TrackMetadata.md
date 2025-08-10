# TrackMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additional_info** | [**AdditionalInfo**](AdditionalInfo.md) |  | [optional] 
**artist_name** | **str** |  | [optional] 
**brainzplayer_metadata** | [**TrackMetadataBrainzplayerMetadata**](TrackMetadataBrainzplayerMetadata.md) |  | [optional] 
**mbid_mapping** | [**MbidMapping**](MbidMapping.md) |  | [optional] 
**release_name** | **str** |  | [optional] 
**track_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.track_metadata import TrackMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of TrackMetadata from a JSON string
track_metadata_instance = TrackMetadata.from_json(json)
# print the JSON string representation of the object
print(TrackMetadata.to_json())

# convert the object into a dict
track_metadata_dict = track_metadata_instance.to_dict()
# create an instance of TrackMetadata from a dict
track_metadata_from_dict = TrackMetadata.from_dict(track_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


