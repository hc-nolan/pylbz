# MusicBrainzArtist


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**area** | **str** |  | [optional] 
**artist_mbid** | **str** |  | [optional] 
**begin_year** | **int** |  | [optional] 
**end_year** | **int** |  | [optional] 
**gender** | **str** |  | [optional] 
**join_phrase** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**rels** | [**Rels1**](Rels1.md) |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pylbz.models.music_brainz_artist import MusicBrainzArtist

# TODO update the JSON string below
json = "{}"
# create an instance of MusicBrainzArtist from a JSON string
music_brainz_artist_instance = MusicBrainzArtist.from_json(json)
# print the JSON string representation of the object
print(MusicBrainzArtist.to_json())

# convert the object into a dict
music_brainz_artist_dict = music_brainz_artist_instance.to_dict()
# create an instance of MusicBrainzArtist from a dict
music_brainz_artist_from_dict = MusicBrainzArtist.from_dict(music_brainz_artist_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


