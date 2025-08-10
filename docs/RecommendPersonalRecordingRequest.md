# RecommendPersonalRecordingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metadata** | [**RecommendPersonalRecordingRequestMetadata**](RecommendPersonalRecordingRequestMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.recommend_personal_recording_request import RecommendPersonalRecordingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RecommendPersonalRecordingRequest from a JSON string
recommend_personal_recording_request_instance = RecommendPersonalRecordingRequest.from_json(json)
# print the JSON string representation of the object
print(RecommendPersonalRecordingRequest.to_json())

# convert the object into a dict
recommend_personal_recording_request_dict = recommend_personal_recording_request_instance.to_dict()
# create an instance of RecommendPersonalRecordingRequest from a dict
recommend_personal_recording_request_from_dict = RecommendPersonalRecordingRequest.from_dict(recommend_personal_recording_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


