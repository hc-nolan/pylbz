# ColorPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**releases** | [**List[ColorPayloadReleasesInner]**](ColorPayloadReleasesInner.md) |  | 

## Example

```python
from pylbz.models.color_payload import ColorPayload

# TODO update the JSON string below
json = "{}"
# create an instance of ColorPayload from a JSON string
color_payload_instance = ColorPayload.from_json(json)
# print the JSON string representation of the object
print(ColorPayload.to_json())

# convert the object into a dict
color_payload_dict = color_payload_instance.to_dict()
# create an instance of ColorPayload from a dict
color_payload_from_dict = ColorPayload.from_dict(color_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


