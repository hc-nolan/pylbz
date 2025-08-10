# CreateNotificationRequestMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 

## Example

```python
from pylbz.models.create_notification_request_metadata import CreateNotificationRequestMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of CreateNotificationRequestMetadata from a JSON string
create_notification_request_metadata_instance = CreateNotificationRequestMetadata.from_json(json)
# print the JSON string representation of the object
print(CreateNotificationRequestMetadata.to_json())

# convert the object into a dict
create_notification_request_metadata_dict = create_notification_request_metadata_instance.to_dict()
# create an instance of CreateNotificationRequestMetadata from a dict
create_notification_request_metadata_from_dict = CreateNotificationRequestMetadata.from_dict(create_notification_request_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


