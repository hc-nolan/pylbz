# FeedEventsListensSimilarPayloadEventsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**created** | **int** |  | [optional] 
**event_type** | **str** |  | [optional] 
**hidden** | **bool** |  | [optional] 
**metadata** | [**Metadata**](Metadata.md) |  | [optional] 
**similarity** | **int** |  | [optional] 
**user_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.feed_events_listens_similar_payload_events_inner import FeedEventsListensSimilarPayloadEventsInner

# TODO update the JSON string below
json = "{}"
# create an instance of FeedEventsListensSimilarPayloadEventsInner from a JSON string
feed_events_listens_similar_payload_events_inner_instance = FeedEventsListensSimilarPayloadEventsInner.from_json(json)
# print the JSON string representation of the object
print(FeedEventsListensSimilarPayloadEventsInner.to_json())

# convert the object into a dict
feed_events_listens_similar_payload_events_inner_dict = feed_events_listens_similar_payload_events_inner_instance.to_dict()
# create an instance of FeedEventsListensSimilarPayloadEventsInner from a dict
feed_events_listens_similar_payload_events_inner_from_dict = FeedEventsListensSimilarPayloadEventsInner.from_dict(feed_events_listens_similar_payload_events_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


