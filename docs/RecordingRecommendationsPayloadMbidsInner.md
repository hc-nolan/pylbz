# RecordingRecommendationsPayloadMbidsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**latest_listened_at** | **str** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**score** | **int** |  | [optional] 

## Example

```python
from pylbz.models.recording_recommendations_payload_mbids_inner import RecordingRecommendationsPayloadMbidsInner

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingRecommendationsPayloadMbidsInner from a JSON string
recording_recommendations_payload_mbids_inner_instance = RecordingRecommendationsPayloadMbidsInner.from_json(json)
# print the JSON string representation of the object
print(RecordingRecommendationsPayloadMbidsInner.to_json())

# convert the object into a dict
recording_recommendations_payload_mbids_inner_dict = recording_recommendations_payload_mbids_inner_instance.to_dict()
# create an instance of RecordingRecommendationsPayloadMbidsInner from a dict
recording_recommendations_payload_mbids_inner_from_dict = RecordingRecommendationsPayloadMbidsInner.from_dict(recording_recommendations_payload_mbids_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


