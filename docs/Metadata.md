# Metadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **int** |  | [optional] 
**relationship_type** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**blurb_content** | **str** |  | [optional] 
**inserted_at** | **int** |  | [optional] 
**listened_at** | **int** |  | [optional] 
**listened_at_iso** | **str** |  | [optional] 
**playing_now** | **bool** |  | [optional] 
**track_metadata** | [**TrackMetadata**](TrackMetadata.md) |  | [optional] 
**user_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.metadata import Metadata

# TODO update the JSON string below
json = "{}"
# create an instance of Metadata from a JSON string
metadata_instance = Metadata.from_json(json)
# print the JSON string representation of the object
print(Metadata.to_json())

# convert the object into a dict
metadata_dict = metadata_instance.to_dict()
# create an instance of Metadata from a dict
metadata_from_dict = Metadata.from_dict(metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


