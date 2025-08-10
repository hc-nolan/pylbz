# MbidMapping


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbids** | **List[str]** |  | [optional] 
**artists** | [**List[TopReleasesForUserPayloadReleasesInnerArtistsInner]**](TopReleasesForUserPayloadReleasesInnerArtistsInner.md) |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**recording_name** | **str** |  | [optional] 
**release_mbid** | **str** |  | [optional] 

## Example

```python
from pylbz.models.mbid_mapping import MbidMapping

# TODO update the JSON string below
json = "{}"
# create an instance of MbidMapping from a JSON string
mbid_mapping_instance = MbidMapping.from_json(json)
# print the JSON string representation of the object
print(MbidMapping.to_json())

# convert the object into a dict
mbid_mapping_dict = mbid_mapping_instance.to_dict()
# create an instance of MbidMapping from a dict
mbid_mapping_from_dict = MbidMapping.from_dict(mbid_mapping_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


