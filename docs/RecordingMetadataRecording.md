# RecordingMetadataRecording


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**length** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**rels** | [**List[Rels]**](Rels.md) |  | [optional] 

## Example

```python
from pylbz.models.recording_metadata_recording import RecordingMetadataRecording

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingMetadataRecording from a JSON string
recording_metadata_recording_instance = RecordingMetadataRecording.from_json(json)
# print the JSON string representation of the object
print(RecordingMetadataRecording.to_json())

# convert the object into a dict
recording_metadata_recording_dict = recording_metadata_recording_instance.to_dict()
# create an instance of RecordingMetadataRecording from a dict
recording_metadata_recording_from_dict = RecordingMetadataRecording.from_dict(recording_metadata_recording_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


