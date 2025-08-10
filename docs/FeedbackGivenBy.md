# FeedbackGivenBy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**feedback** | [**List[FeedbackGivenByFeedbackInner]**](FeedbackGivenByFeedbackInner.md) |  | 
**offset** | **int** |  | 
**total_count** | **int** |  | 
**user_name** | **str** |  | 

## Example

```python
from pylbz.models.feedback_given_by import FeedbackGivenBy

# TODO update the JSON string below
json = "{}"
# create an instance of FeedbackGivenBy from a JSON string
feedback_given_by_instance = FeedbackGivenBy.from_json(json)
# print the JSON string representation of the object
print(FeedbackGivenBy.to_json())

# convert the object into a dict
feedback_given_by_dict = feedback_given_by_instance.to_dict()
# create an instance of FeedbackGivenBy from a dict
feedback_given_by_from_dict = FeedbackGivenBy.from_dict(feedback_given_by_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


