# RecordingFeedbackRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_mbid** | **str** |  | [optional] 
**recording_msid** | **str** |  | [optional] 
**score** | **int** |  | [optional] 

## Example

```python
from pylbz.models.recording_feedback_request import RecordingFeedbackRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingFeedbackRequest from a JSON string
recording_feedback_request_instance = RecordingFeedbackRequest.from_json(json)
# print the JSON string representation of the object
print(RecordingFeedbackRequest.to_json())

# convert the object into a dict
recording_feedback_request_dict = recording_feedback_request_instance.to_dict()
# create an instance of RecordingFeedbackRequest from a dict
recording_feedback_request_from_dict = RecordingFeedbackRequest.from_dict(recording_feedback_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


