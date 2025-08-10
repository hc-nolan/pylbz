# DailyActivityForUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**DailyActivityForUserPayload**](DailyActivityForUserPayload.md) |  | 

## Example

```python
from pylbz.models.daily_activity_for_user import DailyActivityForUser

# TODO update the JSON string below
json = "{}"
# create an instance of DailyActivityForUser from a JSON string
daily_activity_for_user_instance = DailyActivityForUser.from_json(json)
# print the JSON string representation of the object
print(DailyActivityForUser.to_json())

# convert the object into a dict
daily_activity_for_user_dict = daily_activity_for_user_instance.to_dict()
# create an instance of DailyActivityForUser from a dict
daily_activity_for_user_from_dict = DailyActivityForUser.from_dict(daily_activity_for_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


