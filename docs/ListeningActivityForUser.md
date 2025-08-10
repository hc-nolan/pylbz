# ListeningActivityForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**ListeningActivityForUserPayload**](ListeningActivityForUserPayload.md) |  | 

## Example

```python
from pylbz.models.listening_activity_for_user import ListeningActivityForUser

# TODO update the JSON string below
json = "{}"
# create an instance of ListeningActivityForUser from a JSON string
listening_activity_for_user_instance = ListeningActivityForUser.from_json(json)
# print the JSON string representation of the object
print(ListeningActivityForUser.to_json())

# convert the object into a dict
listening_activity_for_user_dict = listening_activity_for_user_instance.to_dict()
# create an instance of ListeningActivityForUser from a dict
listening_activity_for_user_from_dict = ListeningActivityForUser.from_dict(listening_activity_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


