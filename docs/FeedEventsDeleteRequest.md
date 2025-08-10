# FeedEventsDeleteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_type** | **str** |  | [optional] 
**id** | **int** |  | [optional] 

## Example

```python
from pylbz.models.feed_events_delete_request import FeedEventsDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FeedEventsDeleteRequest from a JSON string
feed_events_delete_request_instance = FeedEventsDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(FeedEventsDeleteRequest.to_json())

# convert the object into a dict
feed_events_delete_request_dict = feed_events_delete_request_instance.to_dict()
# create an instance of FeedEventsDeleteRequest from a dict
feed_events_delete_request_from_dict = FeedEventsDeleteRequest.from_dict(feed_events_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


