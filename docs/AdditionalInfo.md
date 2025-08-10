# AdditionalInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**media_player** | **str** |  | [optional] 
**media_player_version** | **str** |  | [optional] 
**submission_client** | **str** |  | [optional] 
**submission_client_version** | **str** |  | [optional] 
**music_service** | **str** |  | [optional] 
**music_service_name** | **str** |  | [optional] 
**origin_url** | **str** |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**artist_mbids** | **List[str]** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**recording_msid** | **str** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**duration** | **int** |  | [optional] 
**duration_ms** | **int** |  | [optional] 
**tracknumber** | **int** |  | [optional] 
**release_group_mbid** | **str** |  | [optional] 
**track_mbid** | **str** |  | [optional] 
**work_mbids** | **List[str]** |  | [optional] 
**isrc** | **str** |  | [optional] 
**spotify_id** | **str** |  | [optional] 
**discnumber** | **int** |  | [optional] 
**listening_from** | **str** |  | [optional] 
**release_artist_name** | **str** |  | [optional] 
**release_artist_names** | **List[str]** |  | [optional] 
**spotify_album_artist_ids** | **List[str]** |  | [optional] 
**spotify_album_id** | **str** |  | [optional] 
**spotify_artist_ids** | **List[str]** |  | [optional] 
**youtube_id** | **str** |  | [optional] 
**albumartist** | **str** |  | [optional] 
**comment** | **str** |  | [optional] 
**var_date** | **str** |  | [optional] 
**genre** | **str** |  | [optional] 
**artist_names** | **List[str]** |  | [optional] 
**track_number** | **str** |  | [optional] 

## Example

```python
from pylbz.models.additional_info import AdditionalInfo

# TODO update the JSON string below
json = "{}"
# create an instance of AdditionalInfo from a JSON string
additional_info_instance = AdditionalInfo.from_json(json)
# print the JSON string representation of the object
print(AdditionalInfo.to_json())

# convert the object into a dict
additional_info_dict = additional_info_instance.to_dict()
# create an instance of AdditionalInfo from a dict
additional_info_from_dict = AdditionalInfo.from_dict(additional_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


