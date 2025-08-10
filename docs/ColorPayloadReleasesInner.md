# ColorPayloadReleasesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_name** | **str** |  | [optional] 
**caa_id** | **int** |  | [optional] 
**color** | **List[int]** |  | [optional] 
**dist** | **int** |  | [optional] 
**recordings** | [**List[ColorPayloadReleasesInnerRecordingsInner]**](ColorPayloadReleasesInnerRecordingsInner.md) |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.color_payload_releases_inner import ColorPayloadReleasesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ColorPayloadReleasesInner from a JSON string
color_payload_releases_inner_instance = ColorPayloadReleasesInner.from_json(json)
# print the JSON string representation of the object
print(ColorPayloadReleasesInner.to_json())

# convert the object into a dict
color_payload_releases_inner_dict = color_payload_releases_inner_instance.to_dict()
# create an instance of ColorPayloadReleasesInner from a dict
color_payload_releases_inner_from_dict = ColorPayloadReleasesInner.from_dict(color_payload_releases_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


