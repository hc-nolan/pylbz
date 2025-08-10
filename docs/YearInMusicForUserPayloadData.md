# YearInMusicForUserPayloadData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_map** | [**List[ArtistMapForUserPayloadArtistMapInner]**](ArtistMapForUserPayloadArtistMapInner.md) |  | 
**day_of_week** | **str** |  | 
**listens_per_day** | [**List[ListeningActivityForUserPayloadListeningActivityInner]**](ListeningActivityForUserPayloadListeningActivityInner.md) |  | 
**most_listened_year** | **Dict[str, int]** |  | 
**new_releases_of_top_artists** | [**List[YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner]**](YearInMusicForUserPayloadDataNewReleasesOfTopArtistsInner.md) |  | 
**playlist_top_discoveries_for_year** | [**Playlist**](Playlist.md) |  | 
**playlist_top_missed_recordings_for_year** | [**Playlist**](Playlist.md) |  | 
**similar_users** | **Dict[str, int]** |  | 
**top_artists** | [**List[TopArtistsForUserPayloadArtistsInner]**](TopArtistsForUserPayloadArtistsInner.md) |  | 
**top_genres** | [**List[YearInMusicForUserPayloadDataTopGenresInner]**](YearInMusicForUserPayloadDataTopGenresInner.md) |  | 
**top_recordings** | [**List[TopRecordingsForUserPayloadRecordingsInner]**](TopRecordingsForUserPayloadRecordingsInner.md) |  | 
**top_release_groups** | [**List[ReleaseGroupsInner]**](ReleaseGroupsInner.md) |  | 
**total_artists_count** | **int** |  | 
**total_listen_count** | **int** |  | 
**total_listening_time** | **int** |  | 
**total_new_artists_discovered** | **int** |  | 
**total_recordings_count** | **int** |  | 
**total_release_groups_count** | **int** |  | 

## Example

```python
from pylbz.models.year_in_music_for_user_payload_data import YearInMusicForUserPayloadData

# TODO update the JSON string below
json = "{}"
# create an instance of YearInMusicForUserPayloadData from a JSON string
year_in_music_for_user_payload_data_instance = YearInMusicForUserPayloadData.from_json(json)
# print the JSON string representation of the object
print(YearInMusicForUserPayloadData.to_json())

# convert the object into a dict
year_in_music_for_user_payload_data_dict = year_in_music_for_user_payload_data_instance.to_dict()
# create an instance of YearInMusicForUserPayloadData from a dict
year_in_music_for_user_payload_data_from_dict = YearInMusicForUserPayloadData.from_dict(year_in_music_for_user_payload_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


