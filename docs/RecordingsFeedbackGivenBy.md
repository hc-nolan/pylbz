# RecordingsFeedbackGivenBy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feedback** | [**List[FeedbackGivenByFeedbackInner]**](FeedbackGivenByFeedbackInner.md) |  | 
**user_name** | **str** |  | 

## Example

```python
from pylbz.models.recordings_feedback_given_by import RecordingsFeedbackGivenBy

# TODO update the JSON string below
json = "{}"
# create an instance of RecordingsFeedbackGivenBy from a JSON string
recordings_feedback_given_by_instance = RecordingsFeedbackGivenBy.from_json(json)
# print the JSON string representation of the object
print(RecordingsFeedbackGivenBy.to_json())

# convert the object into a dict
recordings_feedback_given_by_dict = recordings_feedback_given_by_instance.to_dict()
# create an instance of RecordingsFeedbackGivenBy from a dict
recordings_feedback_given_by_from_dict = RecordingsFeedbackGivenBy.from_dict(recordings_feedback_given_by_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


