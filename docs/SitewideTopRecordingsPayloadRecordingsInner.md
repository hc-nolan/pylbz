# SitewideTopRecordingsPayloadRecordingsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artists** | **List[str]** |  | [optional] 
**artist_mbids** | **List[str]** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 
**track_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.sitewide_top_recordings_payload_recordings_inner import SitewideTopRecordingsPayloadRecordingsInner

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideTopRecordingsPayloadRecordingsInner from a JSON string
sitewide_top_recordings_payload_recordings_inner_instance = SitewideTopRecordingsPayloadRecordingsInner.from_json(json)
# print the JSON string representation of the object
print(SitewideTopRecordingsPayloadRecordingsInner.to_json())

# convert the object into a dict
sitewide_top_recordings_payload_recordings_inner_dict = sitewide_top_recordings_payload_recordings_inner_instance.to_dict()
# create an instance of SitewideTopRecordingsPayloadRecordingsInner from a dict
sitewide_top_recordings_payload_recordings_inner_from_dict = SitewideTopRecordingsPayloadRecordingsInner.from_dict(sitewide_top_recordings_payload_recordings_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


