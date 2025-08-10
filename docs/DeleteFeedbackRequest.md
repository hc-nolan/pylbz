# DeleteFeedbackRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_mbid** | **str** |  | [optional] 

## Example

```python
from pylbz.models.delete_feedback_request import DeleteFeedbackRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteFeedbackRequest from a JSON string
delete_feedback_request_instance = DeleteFeedbackRequest.from_json(json)
# print the JSON string representation of the object
print(DeleteFeedbackRequest.to_json())

# convert the object into a dict
delete_feedback_request_dict = delete_feedback_request_instance.to_dict()
# create an instance of DeleteFeedbackRequest from a dict
delete_feedback_request_from_dict = DeleteFeedbackRequest.from_dict(delete_feedback_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


