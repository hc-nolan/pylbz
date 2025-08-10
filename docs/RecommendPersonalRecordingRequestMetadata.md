# RecommendPersonalRecordingRequestMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recording_msid** | **str** |  | [optional] 
**recording_mbid** | **str** |  | [optional] 
**users** | **str** |  | [optional] 
**blurb_content** | **str** |  | [optional] 

## Example

```python
from pylbz.models.recommend_personal_recording_request_metadata import RecommendPersonalRecordingRequestMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of RecommendPersonalRecordingRequestMetadata from a JSON string
recommend_personal_recording_request_metadata_instance = RecommendPersonalRecordingRequestMetadata.from_json(json)
# print the JSON string representation of the object
print(RecommendPersonalRecordingRequestMetadata.to_json())

# convert the object into a dict
recommend_personal_recording_request_metadata_dict = recommend_personal_recording_request_metadata_instance.to_dict()
# create an instance of RecommendPersonalRecordingRequestMetadata from a dict
recommend_personal_recording_request_metadata_from_dict = RecommendPersonalRecordingRequestMetadata.from_dict(recommend_personal_recording_request_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


