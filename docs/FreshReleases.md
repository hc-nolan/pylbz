# FreshReleases


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payload** | [**FreshReleasesPayload**](FreshReleasesPayload.md) |  | 

## Example

```python
from pylbz.models.fresh_releases import FreshReleases

# TODO update the JSON string below
json = "{}"
# create an instance of FreshReleases from a JSON string
fresh_releases_instance = FreshReleases.from_json(json)
# print the JSON string representation of the object
print(FreshReleases.to_json())

# convert the object into a dict
fresh_releases_dict = fresh_releases_instance.to_dict()
# create an instance of FreshReleases from a dict
fresh_releases_from_dict = FreshReleases.from_dict(fresh_releases_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


