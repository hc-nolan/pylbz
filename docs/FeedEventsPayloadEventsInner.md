# FeedEventsPayloadEventsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **int** |  | [optional] 
**event_type** | **str** |  | [optional] 
**hidden** | **bool** |  | [optional] 
**id** | **int** |  | [optional] 
**message** | **str** |  | [optional] 
**metadata** | [**Metadata**](Metadata.md) |  | [optional] 
**user_name** | **str** |  | [optional] 
**similarity** | **float** |  | [optional] 

## Example

```python
from pylbz.models.feed_events_payload_events_inner import FeedEventsPayloadEventsInner

# TODO update the JSON string below
json = "{}"
# create an instance of FeedEventsPayloadEventsInner from a JSON string
feed_events_payload_events_inner_instance = FeedEventsPayloadEventsInner.from_json(json)
# print the JSON string representation of the object
print(FeedEventsPayloadEventsInner.to_json())

# convert the object into a dict
feed_events_payload_events_inner_dict = feed_events_payload_events_inner_instance.to_dict()
# create an instance of FeedEventsPayloadEventsInner from a dict
feed_events_payload_events_inner_from_dict = FeedEventsPayloadEventsInner.from_dict(feed_events_payload_events_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


