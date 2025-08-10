# FeedEventsPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | [optional] 
**events** | [**List[FeedEventsPayloadEventsInner]**](FeedEventsPayloadEventsInner.md) |  | [optional] 
**user_id** | **str** |  | [optional] 

## Example

```python
from pylbz.models.feed_events_payload import FeedEventsPayload

# TODO update the JSON string below
json = "{}"
# create an instance of FeedEventsPayload from a JSON string
feed_events_payload_instance = FeedEventsPayload.from_json(json)
# print the JSON string representation of the object
print(FeedEventsPayload.to_json())

# convert the object into a dict
feed_events_payload_dict = feed_events_payload_instance.to_dict()
# create an instance of FeedEventsPayload from a dict
feed_events_payload_from_dict = FeedEventsPayload.from_dict(feed_events_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


