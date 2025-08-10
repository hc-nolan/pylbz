# Lookup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_credit_name** | **str** |  | [optional] 
**artist_mbids** | **List[str]** |  | [optional] 
**metadata** | [**LookupMetadata**](LookupMetadata.md) |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**recording_name** | **str** |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.lookup import Lookup

# TODO update the JSON string below
json = "{}"
# create an instance of Lookup from a JSON string
lookup_instance = Lookup.from_json(json)
# print the JSON string representation of the object
print(Lookup.to_json())

# convert the object into a dict
lookup_dict = lookup_instance.to_dict()
# create an instance of Lookup from a dict
lookup_from_dict = Lookup.from_dict(lookup_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


