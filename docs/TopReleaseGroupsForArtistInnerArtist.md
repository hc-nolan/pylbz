# TopReleaseGroupsForArtistInnerArtist


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artist_credit_id** | **int** |  | [optional] 
**artists** | [**List[MusicBrainzArtist]**](MusicBrainzArtist.md) |  | [optional] 
**name** | **str** |  | [optional] 

## Example

```python
from pylbz.models.top_release_groups_for_artist_inner_artist import TopReleaseGroupsForArtistInnerArtist

# TODO update the JSON string below
json = "{}"
# create an instance of TopReleaseGroupsForArtistInnerArtist from a JSON string
top_release_groups_for_artist_inner_artist_instance = TopReleaseGroupsForArtistInnerArtist.from_json(json)
# print the JSON string representation of the object
print(TopReleaseGroupsForArtistInnerArtist.to_json())

# convert the object into a dict
top_release_groups_for_artist_inner_artist_dict = top_release_groups_for_artist_inner_artist_instance.to_dict()
# create an instance of TopReleaseGroupsForArtistInnerArtist from a dict
top_release_groups_for_artist_inner_artist_from_dict = TopReleaseGroupsForArtistInnerArtist.from_dict(top_release_groups_for_artist_inner_artist_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


