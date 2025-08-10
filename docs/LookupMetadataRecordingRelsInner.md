# LookupMetadataRecordingRelsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbid** | **str** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**instrument** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.lookup_metadata_recording_rels_inner import LookupMetadataRecordingRelsInner

# TODO update the JSON string below
json = "{}"
# create an instance of LookupMetadataRecordingRelsInner from a JSON string
lookup_metadata_recording_rels_inner_instance = LookupMetadataRecordingRelsInner.from_json(json)
# print the JSON string representation of the object
print(LookupMetadataRecordingRelsInner.to_json())

# convert the object into a dict
lookup_metadata_recording_rels_inner_dict = lookup_metadata_recording_rels_inner_instance.to_dict()
# create an instance of LookupMetadataRecordingRelsInner from a dict
lookup_metadata_recording_rels_inner_from_dict = LookupMetadataRecordingRelsInner.from_dict(lookup_metadata_recording_rels_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


