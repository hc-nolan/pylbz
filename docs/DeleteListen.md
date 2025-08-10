# DeleteListen


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**listened_at** | **int** |  | 
**recording_msid** | **str** |  | 

## Example

```python
from pylbz.models.delete_listen import DeleteListen

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteListen from a JSON string
delete_listen_instance = DeleteListen.from_json(json)
# print the JSON string representation of the object
print(DeleteListen.to_json())

# convert the object into a dict
delete_listen_dict = delete_listen_instance.to_dict()
# create an instance of DeleteListen from a dict
delete_listen_from_dict = DeleteListen.from_dict(delete_listen_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


