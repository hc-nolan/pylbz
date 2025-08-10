# LbRadioTagsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**percent** | **int** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**source** | **str** |  | [optional] 
**tag_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.lb_radio_tags_inner import LbRadioTagsInner

# TODO update the JSON string below
json = "{}"
# create an instance of LbRadioTagsInner from a JSON string
lb_radio_tags_inner_instance = LbRadioTagsInner.from_json(json)
# print the JSON string representation of the object
print(LbRadioTagsInner.to_json())

# convert the object into a dict
lb_radio_tags_inner_dict = lb_radio_tags_inner_instance.to_dict()
# create an instance of LbRadioTagsInner from a dict
lb_radio_tags_inner_from_dict = LbRadioTagsInner.from_dict(lb_radio_tags_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


