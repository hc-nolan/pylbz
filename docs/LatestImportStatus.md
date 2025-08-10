# LatestImportStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | a short string denoting the state of the import | [optional] 
**count** | **int** | the number of listens that have been imported for the user by the importer | [optional] 

## Example

```python
from pylbz.models.latest_import_status import LatestImportStatus

# TODO update the JSON string below
json = "{}"
# create an instance of LatestImportStatus from a JSON string
latest_import_status_instance = LatestImportStatus.from_json(json)
# print the JSON string representation of the object
print(LatestImportStatus.to_json())

# convert the object into a dict
latest_import_status_dict = latest_import_status_instance.to_dict()
# create an instance of LatestImportStatus from a dict
latest_import_status_from_dict = LatestImportStatus.from_dict(latest_import_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


