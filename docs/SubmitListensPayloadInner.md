# SubmitListensPayloadInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**listened_at** | **int** |  | [optional] 
**track_metadata** | [**TrackMetadata**](TrackMetadata.md) |  | [optional] 

## Example

```python
from pylbz.models.submit_listens_payload_inner import SubmitListensPayloadInner

# TODO update the JSON string below
json = "{}"
# create an instance of SubmitListensPayloadInner from a JSON string
submit_listens_payload_inner_instance = SubmitListensPayloadInner.from_json(json)
# print the JSON string representation of the object
print(SubmitListensPayloadInner.to_json())

# convert the object into a dict
submit_listens_payload_inner_dict = submit_listens_payload_inner_instance.to_dict()
# create an instance of SubmitListensPayloadInner from a dict
submit_listens_payload_inner_from_dict = SubmitListensPayloadInner.from_dict(submit_listens_payload_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


