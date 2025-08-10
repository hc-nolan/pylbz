# RecommendRecordingRequestMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_msid** | **str** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 

## Example

```python
from pylbz.models.recommend_recording_request_metadata import RecommendRecordingRequestMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of RecommendRecordingRequestMetadata from a JSON string
recommend_recording_request_metadata_instance = RecommendRecordingRequestMetadata.from_json(json)
# print the JSON string representation of the object
print(RecommendRecordingRequestMetadata.to_json())

# convert the object into a dict
recommend_recording_request_metadata_dict = recommend_recording_request_metadata_instance.to_dict()
# create an instance of RecommendRecordingRequestMetadata from a dict
recommend_recording_request_metadata_from_dict = RecommendRecordingRequestMetadata.from_dict(recommend_recording_request_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


