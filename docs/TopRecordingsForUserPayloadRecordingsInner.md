# TopRecordingsForUserPayloadRecordingsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbids** | **List[str]** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**artists** | [**List[TopReleasesForUserPayloadReleasesInnerArtistsInner]**](TopReleasesForUserPayloadReleasesInnerArtistsInner.md) |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**listen_count** | **int** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 
**track_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.top_recordings_for_user_payload_recordings_inner import TopRecordingsForUserPayloadRecordingsInner

# TODO update the JSON string below
json = "{}"
# create an instance of TopRecordingsForUserPayloadRecordingsInner from a JSON string
top_recordings_for_user_payload_recordings_inner_instance = TopRecordingsForUserPayloadRecordingsInner.from_json(json)
# print the JSON string representation of the object
print(TopRecordingsForUserPayloadRecordingsInner.to_json())

# convert the object into a dict
top_recordings_for_user_payload_recordings_inner_dict = top_recordings_for_user_payload_recordings_inner_instance.to_dict()
# create an instance of TopRecordingsForUserPayloadRecordingsInner from a dict
top_recordings_for_user_payload_recordings_inner_from_dict = TopRecordingsForUserPayloadRecordingsInner.from_dict(top_recordings_for_user_payload_recordings_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


