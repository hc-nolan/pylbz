# ItemDeleteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** |  | [optional] 
**count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.item_delete_request import ItemDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ItemDeleteRequest from a JSON string
item_delete_request_instance = ItemDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(ItemDeleteRequest.to_json())

# convert the object into a dict
item_delete_request_dict = item_delete_request_instance.to_dict()
# create an instance of ItemDeleteRequest from a dict
item_delete_request_from_dict = ItemDeleteRequest.from_dict(item_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


