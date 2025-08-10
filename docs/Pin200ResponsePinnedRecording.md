# Pin200ResponsePinnedRecording


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **int** |  | [optional] 
**pinned_until** | **int** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**recording_msid** | **str** |  | [optional] 
**row_id** | **int** |  | [optional] 
**blurb_content** | **str** |  | [optional] 
**track_metadata** | [**TrackMetadata**](TrackMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.pin200_response_pinned_recording import Pin200ResponsePinnedRecording

# TODO update the JSON string below
json = "{}"
# create an instance of Pin200ResponsePinnedRecording from a JSON string
pin200_response_pinned_recording_instance = Pin200ResponsePinnedRecording.from_json(json)
# print the JSON string representation of the object
print(Pin200ResponsePinnedRecording.to_json())

# convert the object into a dict
pin200_response_pinned_recording_dict = pin200_response_pinned_recording_instance.to_dict()
# create an instance of Pin200ResponsePinnedRecording from a dict
pin200_response_pinned_recording_from_dict = Pin200ResponsePinnedRecording.from_dict(pin200_response_pinned_recording_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


