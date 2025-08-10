# RecordingRecommendations


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**RecordingRecommendationsPayload**](RecordingRecommendationsPayload.md) |  | 

## Example

```python
from pylbz.models.recording_recommendations import RecordingRecommendations

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingRecommendations from a JSON string
recording_recommendations_instance = RecordingRecommendations.from_json(json)
# print the JSON string representation of the object
print(RecordingRecommendations.to_json())

# convert the object into a dict
recording_recommendations_dict = recording_recommendations_instance.to_dict()
# create an instance of RecordingRecommendations from a dict
recording_recommendations_from_dict = RecordingRecommendations.from_dict(recording_recommendations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


