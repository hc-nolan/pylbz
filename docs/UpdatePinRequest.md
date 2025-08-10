# UpdatePinRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blurb_content** | **str** |  | [optional] 

## Example

```python
from pylbz.models.update_pin_request import UpdatePinRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePinRequest from a JSON string
update_pin_request_instance = UpdatePinRequest.from_json(json)
# print the JSON string representation of the object
print(UpdatePinRequest.to_json())

# convert the object into a dict
update_pin_request_dict = update_pin_request_instance.to_dict()
# create an instance of UpdatePinRequest from a dict
update_pin_request_from_dict = UpdatePinRequest.from_dict(update_pin_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


