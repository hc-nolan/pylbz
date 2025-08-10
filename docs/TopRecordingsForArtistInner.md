# TopRecordingsForArtistInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_mbids** | **List[str]** |  | [optional] 
**artist_name** | **str** |  | [optional] 
**artists** | [**List[TopReleasesForUserPayloadReleasesInnerArtistsInner]**](TopReleasesForUserPayloadReleasesInnerArtistsInner.md) |  | [optional] 
**caa_id** | **int** |  | [optional] 
**caa_release_mbid** | **str** |  | [optional] 
**length** | **int** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**recording_name** | **str** |  | [optional] 
**release_color** | [**TopRecordingsForArtistInnerReleaseColor**](TopRecordingsForArtistInnerReleaseColor.md) |  | [optional] 
**release_mbid** | **str** |  | [optional] 
**release_name** | **str** |  | [optional] 
**total_listen_count** | **int** |  | [optional] 
**total_user_count** | **int** |  | [optional] 
**tags** | [**List[TopRecordingsForArtistInnerTagsInner]**](TopRecordingsForArtistInnerTagsInner.md) |  | [optional] 

## Example

```python
from pylbz.models.top_recordings_for_artist_inner import TopRecordingsForArtistInner

# TODO update the JSON string below
json = "{}"
# create an instance of TopRecordingsForArtistInner from a JSON string
top_recordings_for_artist_inner_instance = TopRecordingsForArtistInner.from_json(json)
# print the JSON string representation of the object
print(TopRecordingsForArtistInner.to_json())

# convert the object into a dict
top_recordings_for_artist_inner_dict = top_recordings_for_artist_inner_instance.to_dict()
# create an instance of TopRecordingsForArtistInner from a dict
top_recordings_for_artist_inner_from_dict = TopRecordingsForArtistInner.from_dict(top_recordings_for_artist_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


