# SitewideTopRecordingsPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**offset** | **int** |  | 
**range** | **str** |  | 
**recordings** | [**List[SitewideTopRecordingsPayloadRecordingsInner]**](SitewideTopRecordingsPayloadRecordingsInner.md) |  | 
**to_ts** | **int** |  | 
**total_recording_count** | **int** |  | 

## Example

```python
from pylbz.models.sitewide_top_recordings_payload import SitewideTopRecordingsPayload

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideTopRecordingsPayload from a JSON string
sitewide_top_recordings_payload_instance = SitewideTopRecordingsPayload.from_json(json)
# print the JSON string representation of the object
print(SitewideTopRecordingsPayload.to_json())

# convert the object into a dict
sitewide_top_recordings_payload_dict = sitewide_top_recordings_payload_instance.to_dict()
# create an instance of SitewideTopRecordingsPayload from a dict
sitewide_top_recordings_payload_from_dict = SitewideTopRecordingsPayload.from_dict(sitewide_top_recordings_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


