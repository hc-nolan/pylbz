# LbRadioRecordingsForArtistValueInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_mbid** | **str** |  | [optional] 
**similar_artist_mbid** | **str** |  | [optional] 
**similar_artist_name** | **str** |  | [optional] 
**total_listen_count** | **int** |  | [optional] 

## Example

```python
from pylbz.models.lb_radio_recordings_for_artist_value_inner import LbRadioRecordingsForArtistValueInner

# TODO update the JSON string below
json = "{}"
# create an instance of LbRadioRecordingsForArtistValueInner from a JSON string
lb_radio_recordings_for_artist_value_inner_instance = LbRadioRecordingsForArtistValueInner.from_json(json)
# print the JSON string representation of the object
print(LbRadioRecordingsForArtistValueInner.to_json())

# convert the object into a dict
lb_radio_recordings_for_artist_value_inner_dict = lb_radio_recordings_for_artist_value_inner_instance.to_dict()
# create an instance of LbRadioRecordingsForArtistValueInner from a dict
lb_radio_recordings_for_artist_value_inner_from_dict = LbRadioRecordingsForArtistValueInner.from_dict(lb_radio_recordings_for_artist_value_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


