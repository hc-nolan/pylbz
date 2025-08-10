# FeedEvents


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**FeedEventsPayload**](FeedEventsPayload.md) |  | [optional] 

## Example

```python
from pylbz.models.feed_events import FeedEvents

# TODO update the JSON string below
json = "{}"
# create an instance of FeedEvents from a JSON string
feed_events_instance = FeedEvents.from_json(json)
# print the JSON string representation of the object
print(FeedEvents.to_json())

# convert the object into a dict
feed_events_dict = feed_events_instance.to_dict()
# create an instance of FeedEvents from a dict
feed_events_from_dict = FeedEvents.from_dict(feed_events_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


