# CreateReviewRequestMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity_name** | **str** |  | [optional] 
**entity_id** | **str** |  | [optional] 
**entity_type** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**language** | **str** |  | [optional] 
**rating** | **int** |  | [optional] 

## Example

```python
from pylbz.models.create_review_request_metadata import CreateReviewRequestMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of CreateReviewRequestMetadata from a JSON string
create_review_request_metadata_instance = CreateReviewRequestMetadata.from_json(json)
# print the JSON string representation of the object
print(CreateReviewRequestMetadata.to_json())

# convert the object into a dict
create_review_request_metadata_dict = create_review_request_metadata_instance.to_dict()
# create an instance of CreateReviewRequestMetadata from a dict
create_review_request_metadata_from_dict = CreateReviewRequestMetadata.from_dict(create_review_request_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


