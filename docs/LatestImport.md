# LatestImport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**musicbrainz_id** | **str** | the MusicBrainz ID of the user | 
**latest_import** | **str** | the timestamp of the newest listen submitted in previous imports. Defaults to 0 | 
**status** | [**LatestImportStatus**](LatestImportStatus.md) |  | [optional] 

## Example

```python
from pylbz.models.latest_import import LatestImport

# TODO update the JSON string below
json = "{}"
# create an instance of LatestImport from a JSON string
latest_import_instance = LatestImport.from_json(json)
# print the JSON string representation of the object
print(LatestImport.to_json())

# convert the object into a dict
latest_import_dict = latest_import_instance.to_dict()
# create an instance of LatestImport from a dict
latest_import_from_dict = LatestImport.from_dict(latest_import_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


