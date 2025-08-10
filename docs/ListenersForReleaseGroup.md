# ListenersForReleaseGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**ListenersForReleaseGroupPayload**](ListenersForReleaseGroupPayload.md) |  | 

## Example

```python
from pylbz.models.listeners_for_release_group import ListenersForReleaseGroup

# TODO update the JSON string below
json = "{}"
# create an instance of ListenersForReleaseGroup from a JSON string
listeners_for_release_group_instance = ListenersForReleaseGroup.from_json(json)
# print the JSON string representation of the object
print(ListenersForReleaseGroup.to_json())

# convert the object into a dict
listeners_for_release_group_dict = listeners_for_release_group_instance.to_dict()
# create an instance of ListenersForReleaseGroup from a dict
listeners_for_release_group_from_dict = ListenersForReleaseGroup.from_dict(listeners_for_release_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


