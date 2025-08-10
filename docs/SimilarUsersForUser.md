# SimilarUsersForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**List[SimilarUsersForUserPayloadInner]**](SimilarUsersForUserPayloadInner.md) |  | 

## Example

```python
from pylbz.models.similar_users_for_user import SimilarUsersForUser

# TODO update the JSON string below
json = "{}"
# create an instance of SimilarUsersForUser from a JSON string
similar_users_for_user_instance = SimilarUsersForUser.from_json(json)
# print the JSON string representation of the object
print(SimilarUsersForUser.to_json())

# convert the object into a dict
similar_users_for_user_dict = similar_users_for_user_instance.to_dict()
# create an instance of SimilarUsersForUser from a dict
similar_users_for_user_from_dict = SimilarUsersForUser.from_dict(similar_users_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


