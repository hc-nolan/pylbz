# Rels


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbid** | **str** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**instrument** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.rels import Rels

# TODO update the JSON string below
json = "{}"
# create an instance of Rels from a JSON string
rels_instance = Rels.from_json(json)
# print the JSON string representation of the object
print(Rels.to_json())

# convert the object into a dict
rels_dict = rels_instance.to_dict()
# create an instance of Rels from a dict
rels_from_dict = Rels.from_dict(rels_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


