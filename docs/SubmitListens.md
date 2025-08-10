# SubmitListens


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**listen_type** | [**ListenType**](ListenType.md) |  | 
**payload** | [**List[SubmitListensPayloadInner]**](SubmitListensPayloadInner.md) |  | 

## Example

```python
from pylbz.models.submit_listens import SubmitListens

# TODO update the JSON string below
json = "{}"
# create an instance of SubmitListens from a JSON string
submit_listens_instance = SubmitListens.from_json(json)
# print the JSON string representation of the object
print(SubmitListens.to_json())

# convert the object into a dict
submit_listens_dict = submit_listens_instance.to_dict()
# create an instance of SubmitListens from a dict
submit_listens_from_dict = SubmitListens.from_dict(submit_listens_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


