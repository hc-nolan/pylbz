# SitewideListeningActivityPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_ts** | **int** |  | 
**last_updated** | **int** |  | 
**listening_activity** | [**List[ListeningActivityForUserPayloadListeningActivityInner]**](ListeningActivityForUserPayloadListeningActivityInner.md) |  | 
**range** | **str** |  | 
**to_ts** | **int** |  | 

## Example

```python
from pylbz.models.sitewide_listening_activity_payload import SitewideListeningActivityPayload

# TODO update the JSON string below
json = "{}"
# create an instance of SitewideListeningActivityPayload from a JSON string
sitewide_listening_activity_payload_instance = SitewideListeningActivityPayload.from_json(json)
# print the JSON string representation of the object
print(SitewideListeningActivityPayload.to_json())

# convert the object into a dict
sitewide_listening_activity_payload_dict = sitewide_listening_activity_payload_instance.to_dict()
# create an instance of SitewideListeningActivityPayload from a dict
sitewide_listening_activity_payload_from_dict = SitewideListeningActivityPayload.from_dict(sitewide_listening_activity_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


