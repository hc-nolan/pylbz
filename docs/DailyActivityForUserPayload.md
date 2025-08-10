# DailyActivityForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**daily_activity** | [**DailyActivityForUserPayloadDailyActivity**](DailyActivityForUserPayloadDailyActivity.md) |  | 
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**range** | **str** |  | 
**to_ts** | **int** |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.daily_activity_for_user_payload import DailyActivityForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of DailyActivityForUserPayload from a JSON string
daily_activity_for_user_payload_instance = DailyActivityForUserPayload.from_json(json)
# print the JSON string representation of the object
print(DailyActivityForUserPayload.to_json())

# convert the object into a dict
daily_activity_for_user_payload_dict = daily_activity_for_user_payload_instance.to_dict()
# create an instance of DailyActivityForUserPayload from a dict
daily_activity_for_user_payload_from_dict = DailyActivityForUserPayload.from_dict(daily_activity_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


