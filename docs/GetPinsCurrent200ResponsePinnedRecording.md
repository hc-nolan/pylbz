# GetPinsCurrent200ResponsePinnedRecording


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blurb_content** | **str** |  | [optional] 
**created** | **int** |  | [optional] 
**pinned_until** | **int** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**recording_msid** | **str** |  | [optional] 
**row_id** | **int** |  | [optional] 
**track_metadata** | [**TrackMetadata**](TrackMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.get_pins_current200_response_pinned_recording import GetPinsCurrent200ResponsePinnedRecording

# TODO update the JSON string below
json = "{}"
# create an instance of GetPinsCurrent200ResponsePinnedRecording from a JSON string
get_pins_current200_response_pinned_recording_instance = GetPinsCurrent200ResponsePinnedRecording.from_json(json)
# print the JSON string representation of the object
print(GetPinsCurrent200ResponsePinnedRecording.to_json())

# convert the object into a dict
get_pins_current200_response_pinned_recording_dict = get_pins_current200_response_pinned_recording_instance.to_dict()
# create an instance of GetPinsCurrent200ResponsePinnedRecording from a dict
get_pins_current200_response_pinned_recording_from_dict = GetPinsCurrent200ResponsePinnedRecording.from_dict(get_pins_current200_response_pinned_recording_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


