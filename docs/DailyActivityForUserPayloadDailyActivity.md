# DailyActivityForUserPayloadDailyActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**friday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 
**monday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 
**saturday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 
**sunday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 
**thursday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 
**tuesday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 
**wednesday** | [**List[DailyActivityForUserPayloadDailyActivityFridayInner]**](DailyActivityForUserPayloadDailyActivityFridayInner.md) |  | 

## Example

```python
from pylbz.models.daily_activity_for_user_payload_daily_activity import DailyActivityForUserPayloadDailyActivity

# TODO update the JSON string below
json = "{}"
# create an instance of DailyActivityForUserPayloadDailyActivity from a JSON string
daily_activity_for_user_payload_daily_activity_instance = DailyActivityForUserPayloadDailyActivity.from_json(json)
# print the JSON string representation of the object
print(DailyActivityForUserPayloadDailyActivity.to_json())

# convert the object into a dict
daily_activity_for_user_payload_daily_activity_dict = daily_activity_for_user_payload_daily_activity_instance.to_dict()
# create an instance of DailyActivityForUserPayloadDailyActivity from a dict
daily_activity_for_user_payload_daily_activity_from_dict = DailyActivityForUserPayloadDailyActivity.from_dict(daily_activity_for_user_payload_daily_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


