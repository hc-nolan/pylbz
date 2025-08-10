# LbRadio


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**LbRadioPayload**](LbRadioPayload.md) |  | 

## Example

```python
from pylbz.models.lb_radio import LbRadio

# TODO update the JSON string below
json = "{}"
# create an instance of LbRadio from a JSON string
lb_radio_instance = LbRadio.from_json(json)
# print the JSON string representation of the object
print(LbRadio.to_json())

# convert the object into a dict
lb_radio_dict = lb_radio_instance.to_dict()
# create an instance of LbRadio from a dict
lb_radio_from_dict = LbRadio.from_dict(lb_radio_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


