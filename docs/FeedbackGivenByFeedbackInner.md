# FeedbackGivenByFeedbackInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **int** |  | [optional] 
**rating** | **str** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 

## Example

```python
from pylbz.models.feedback_given_by_feedback_inner import FeedbackGivenByFeedbackInner

# TODO update the JSON string below
json = "{}"
# create an instance of FeedbackGivenByFeedbackInner from a JSON string
feedback_given_by_feedback_inner_instance = FeedbackGivenByFeedbackInner.from_json(json)
# print the JSON string representation of the object
print(FeedbackGivenByFeedbackInner.to_json())

# convert the object into a dict
feedback_given_by_feedback_inner_dict = feedback_given_by_feedback_inner_instance.to_dict()
# create an instance of FeedbackGivenByFeedbackInner from a dict
feedback_given_by_feedback_inner_from_dict = FeedbackGivenByFeedbackInner.from_dict(feedback_given_by_feedback_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


