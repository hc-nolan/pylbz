# LbRadioPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feedback** | **List[str]** |  | 
**jspf** | [**CreatePlaylistRequest**](CreatePlaylistRequest.md) |  | 

## Example

```python
from pylbz.models.lb_radio_payload import LbRadioPayload

# TODO update the JSON string below
json = "{}"
# create an instance of LbRadioPayload from a JSON string
lb_radio_payload_instance = LbRadioPayload.from_json(json)
# print the JSON string representation of the object
print(LbRadioPayload.to_json())

# convert the object into a dict
lb_radio_payload_dict = lb_radio_payload_instance.to_dict()
# create an instance of LbRadioPayload from a dict
lb_radio_payload_from_dict = LbRadioPayload.from_dict(lb_radio_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


