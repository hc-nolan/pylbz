# SearchUsers


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**users** | [**List[SearchUsersUsersInner]**](SearchUsersUsersInner.md) |  | 

## Example

```python
from pylbz.models.search_users import SearchUsers

# TODO update the JSON string below
json = "{}"
# create an instance of SearchUsers from a JSON string
search_users_instance = SearchUsers.from_json(json)
# print the JSON string representation of the object
print(SearchUsers.to_json())

# convert the object into a dict
search_users_dict = search_users_instance.to_dict()
# create an instance of SearchUsers from a dict
search_users_from_dict = SearchUsers.from_dict(search_users_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


