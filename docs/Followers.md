# Followers


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**followers** | **List[str]** |  | 
**user** | **str** |  | 

## Example

```python
from pylbz.models.followers import Followers

# TODO update the JSON string below
json = "{}"
# create an instance of Followers from a JSON string
followers_instance = Followers.from_json(json)
# print the JSON string representation of the object
print(Followers.to_json())

# convert the object into a dict
followers_dict = followers_instance.to_dict()
# create an instance of Followers from a dict
followers_from_dict = Followers.from_dict(followers_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


