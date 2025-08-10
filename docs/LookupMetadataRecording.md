# LookupMetadataRecording


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**length** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**rels** | [**List[LookupMetadataRecordingRelsInner]**](LookupMetadataRecordingRelsInner.md) |  | [optional] 

## Example

```python
from pylbz.models.lookup_metadata_recording import LookupMetadataRecording

# TODO update the JSON string below
json = "{}"
# create an instance of LookupMetadataRecording from a JSON string
lookup_metadata_recording_instance = LookupMetadataRecording.from_json(json)
# print the JSON string representation of the object
print(LookupMetadataRecording.to_json())

# convert the object into a dict
lookup_metadata_recording_dict = lookup_metadata_recording_instance.to_dict()
# create an instance of LookupMetadataRecording from a dict
lookup_metadata_recording_from_dict = LookupMetadataRecording.from_dict(lookup_metadata_recording_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


