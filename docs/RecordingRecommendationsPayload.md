# RecordingRecommendationsPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**entity** | **str** |  | 
**last_updated** | **int** |  | 
**mbids** | [**List[RecordingRecommendationsPayloadMbidsInner]**](RecordingRecommendationsPayloadMbidsInner.md) |  | 
**model_id** | **str** |  | 
**model_url** | **str** |  | 
**offset** | **int** |  | 
**total_mbid_count** | **int** |  | 
**user_name** | **str** |  | 

## Example

```python
from pylbz.models.recording_recommendations_payload import RecordingRecommendationsPayload

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingRecommendationsPayload from a JSON string
recording_recommendations_payload_instance = RecordingRecommendationsPayload.from_json(json)
# print the JSON string representation of the object
print(RecordingRecommendationsPayload.to_json())

# convert the object into a dict
recording_recommendations_payload_dict = recording_recommendations_payload_instance.to_dict()
# create an instance of RecordingRecommendationsPayload from a dict
recording_recommendations_payload_from_dict = RecordingRecommendationsPayload.from_dict(recording_recommendations_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


