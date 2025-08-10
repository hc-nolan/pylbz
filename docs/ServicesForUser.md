# ServicesForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**services** | **List[str]** |  | 
**user_name** | **str** |  | 

## Example

```python
from pylbz.models.services_for_user import ServicesForUser

# TODO update the JSON string below
json = "{}"
# create an instance of ServicesForUser from a JSON string
services_for_user_instance = ServicesForUser.from_json(json)
# print the JSON string representation of the object
print(ServicesForUser.to_json())

# convert the object into a dict
services_for_user_dict = services_for_user_instance.to_dict()
# create an instance of ServicesForUser from a dict
services_for_user_from_dict = ServicesForUser.from_dict(services_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


