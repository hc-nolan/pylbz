# YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_credit_mbids** | **List[str]** |  | [optional] 
**artist_credit_name** | **str** |  | [optional] 
**artists** | [**List[TopReleasesForUserPayloadReleasesInnerArtistsInner]**](TopReleasesForUserPayloadReleasesInnerArtistsInner.md) |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**release_group_mbid** | **str** |  | [optional] 
**title** | **str** |  | [optional] 

## Example

```python
from pylbz.models.year_in_music_for_user_payload_data_new_releases_of_top_artists_inner import YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner

# TODO update the JSON string below
json = "{}"
# create an instance of YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner from a JSON string
year_in_music_for_user_payload_data_new_releases_of_top_artists_inner_instance = YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner.from_json(json)
# print the JSON string representation of the object
print(YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner.to_json())

# convert the object into a dict
year_in_music_for_user_payload_data_new_releases_of_top_artists_inner_dict = year_in_music_for_user_payload_data_new_releases_of_top_artists_inner_instance.to_dict()
# create an instance of YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner from a dict
year_in_music_for_user_payload_data_new_releases_of_top_artists_inner_from_dict = YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner.from_dict(year_in_music_for_user_payload_data_new_releases_of_top_artists_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


