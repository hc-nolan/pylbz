# CreateReviewRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metadata** | [**CreateReviewRequestMetadata**](CreateReviewRequestMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.create_review_request import CreateReviewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateReviewRequest from a JSON string
create_review_request_instance = CreateReviewRequest.from_json(json)
# print the JSON string representation of the object
print(CreateReviewRequest.to_json())

# convert the object into a dict
create_review_request_dict = create_review_request_instance.to_dict()
# create an instance of CreateReviewRequest from a dict
create_review_request_from_dict = CreateReviewRequest.from_dict(create_review_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


