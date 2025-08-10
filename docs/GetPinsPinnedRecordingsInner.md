# GetPinsPinnedRecordingsInner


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
from pylbz.models.get_pins_pinned_recordings_inner import GetPinsPinnedRecordingsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetPinsPinnedRecordingsInner from a JSON string
get_pins_pinned_recordings_inner_instance = GetPinsPinnedRecordingsInner.from_json(json)
# print the JSON string representation of the object
print(GetPinsPinnedRecordingsInner.to_json())

# convert the object into a dict
get_pins_pinned_recordings_inner_dict = get_pins_pinned_recordings_inner_instance.to_dict()
# create an instance of GetPinsPinnedRecordingsInner from a dict
get_pins_pinned_recordings_inner_from_dict = GetPinsPinnedRecordingsInner.from_dict(get_pins_pinned_recordings_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


