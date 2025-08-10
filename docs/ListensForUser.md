# ListensForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**ListensForUserPayload**](ListensForUserPayload.md) |  | 

## Example

```python
from pylbz.models.listens_for_user import ListensForUser

# TODO update the JSON string below
json = "{}"
# create an instance of ListensForUser from a JSON string
listens_for_user_instance = ListensForUser.from_json(json)
# print the JSON string representation of the object
print(ListensForUser.to_json())

# convert the object into a dict
listens_for_user_dict = listens_for_user_instance.to_dict()
# create an instance of ListensForUser from a dict
listens_for_user_from_dict = ListensForUser.from_dict(listens_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


