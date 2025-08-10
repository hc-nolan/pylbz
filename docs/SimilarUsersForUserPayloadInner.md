# SimilarUsersForUserPayloadInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**similarity** | **int** |  | [optional] 
**user_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.similar_users_for_user_payload_inner import SimilarUsersForUserPayloadInner

# TODO update the JSON string below
json = "{}"
# create an instance of SimilarUsersForUserPayloadInner from a JSON string
similar_users_for_user_payload_inner_instance = SimilarUsersForUserPayloadInner.from_json(json)
# print the JSON string representation of the object
print(SimilarUsersForUserPayloadInner.to_json())

# convert the object into a dict
similar_users_for_user_payload_inner_dict = similar_users_for_user_payload_inner_instance.to_dict()
# create an instance of SimilarUsersForUserPayloadInner from a dict
similar_users_for_user_payload_inner_from_dict = SimilarUsersForUserPayloadInner.from_dict(similar_users_for_user_payload_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


