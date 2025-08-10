# RecommendRecordingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metadata** | [**RecommendRecordingRequestMetadata**](RecommendRecordingRequestMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.recommend_recording_request import RecommendRecordingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RecommendRecordingRequest from a JSON string
recommend_recording_request_instance = RecommendRecordingRequest.from_json(json)
# print the JSON string representation of the object
print(RecommendRecordingRequest.to_json())

# convert the object into a dict
recommend_recording_request_dict = recommend_recording_request_instance.to_dict()
# create an instance of RecommendRecordingRequest from a dict
recommend_recording_request_from_dict = RecommendRecordingRequest.from_dict(recommend_recording_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


