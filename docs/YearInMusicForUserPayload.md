# YearInMusicForUserPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**YearInMusicForUserPayloadData**](YearInMusicForUserPayloadData.md) |  | 
**user_name** | **str** |  | 

## Example

```python
from pylbz.models.year_in_music_for_user_payload import YearInMusicForUserPayload

# TODO update the JSON string below
json = "{}"
# create an instance of YearInMusicForUserPayload from a JSON string
year_in_music_for_user_payload_instance = YearInMusicForUserPayload.from_json(json)
# print the JSON string representation of the object
print(YearInMusicForUserPayload.to_json())

# convert the object into a dict
year_in_music_for_user_payload_dict = year_in_music_for_user_payload_instance.to_dict()
# create an instance of YearInMusicForUserPayload from a dict
year_in_music_for_user_payload_from_dict = YearInMusicForUserPayload.from_dict(year_in_music_for_user_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


