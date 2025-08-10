# FeedEventsListensSimilarPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**events** | [**List[FeedEventsListensSimilarPayloadEventsInner]**](FeedEventsListensSimilarPayloadEventsInner.md) |  | 
**user_id** | **str** |  | 

## Example

```python
from pylbz.models.feed_events_listens_similar_payload import FeedEventsListensSimilarPayload

# TODO update the JSON string below
json = "{}"
# create an instance of FeedEventsListensSimilarPayload from a JSON string
feed_events_listens_similar_payload_instance = FeedEventsListensSimilarPayload.from_json(json)
# print the JSON string representation of the object
print(FeedEventsListensSimilarPayload.to_json())

# convert the object into a dict
feed_events_listens_similar_payload_dict = feed_events_listens_similar_payload_instance.to_dict()
# create an instance of FeedEventsListensSimilarPayload from a dict
feed_events_listens_similar_payload_from_dict = FeedEventsListensSimilarPayload.from_dict(feed_events_listens_similar_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


