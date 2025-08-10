# ListenCountForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**ListenCountForUserPayload**](ListenCountForUserPayload.md) |  | 

## Example

```python
from pylbz.models.listen_count_for_user import ListenCountForUser

# TODO update the JSON string below
json = "{}"
# create an instance of ListenCountForUser from a JSON string
listen_count_for_user_instance = ListenCountForUser.from_json(json)
# print the JSON string representation of the object
print(ListenCountForUser.to_json())

# convert the object into a dict
listen_count_for_user_dict = listen_count_for_user_instance.to_dict()
# create an instance of ListenCountForUser from a dict
listen_count_for_user_from_dict = ListenCountForUser.from_dict(listen_count_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


