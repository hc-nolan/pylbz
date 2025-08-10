# pylbz.LbRecommendationsApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_feedback**](LbRecommendationsApi.md#delete_feedback) | **POST** /1/recommendations/feedback/delete | Delete feedback for a user. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one recording mbid in the payload.
[**feedback_given_by**](LbRecommendationsApi.md#feedback_given_by) | **GET** /1/recommendations/feedback/user/{user_name} | Get feedback given by user &#39;user_name&#39;.
[**recording_recommendations**](LbRecommendationsApi.md#recording_recommendations) | **GET** /1/cf/recommendation/user/{user_name}/recording | Get recommendations sorted on rating and ratings for user &#39;user_name&#39;.
[**recordings_feedback_given_by**](LbRecommendationsApi.md#recordings_feedback_given_by) | **GET** /1/recommendations/feedback/user/{user_name}/recordings | Get feedback given by user &#39;user_name&#39; for the list of recordings supplied.
[**submit_feedback**](LbRecommendationsApi.md#submit_feedback) | **POST** /1/recommendation/feedback/submit | Submit recommendation feedback. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one feedback in the payload.


# **delete_feedback**
> delete_feedback(delete_feedback_request)

Delete feedback for a user. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one recording mbid in the payload.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.delete_feedback_request import DeleteFeedbackRequest
from pylbz.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.listenbrainz.org
# See configuration.py for a list of all supported configuration parameters.
configuration = pylbz.Configuration(
    host = "https://api.listenbrainz.org"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pylbz.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pylbz.LbRecommendationsApi(api_client)
    delete_feedback_request = pylbz.DeleteFeedbackRequest() # DeleteFeedbackRequest | 

    try:
        # Delete feedback for a user. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one recording mbid in the payload.
        api_instance.delete_feedback(delete_feedback_request)
    except Exception as e:
        print("Exception when calling LbRecommendationsApi->delete_feedback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delete_feedback_request** | [**DeleteFeedbackRequest**](DeleteFeedbackRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Feedback accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **feedback_given_by**
> FeedbackGivenBy feedback_given_by(user_name, rating=rating, count=count, offset=offset)

Get feedback given by user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.feedback_given_by import FeedbackGivenBy
from pylbz.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.listenbrainz.org
# See configuration.py for a list of all supported configuration parameters.
configuration = pylbz.Configuration(
    host = "https://api.listenbrainz.org"
)


# Enter a context with an instance of the API client
with pylbz.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pylbz.LbRecommendationsApi(api_client)
    user_name = 'user_name_example' # str | The MusicBrainz ID of the user whose timeline is being requested.
    rating = 'rating_example' # str | Optional, refer to db/model/recommendation_feedback.py for allowed rating values. (optional)
    count = 25 # int | Optional, number of recording mbids to return. (optional) (default to 25)
    offset = 25 # int | Optional, number of mbids to skip from the beginning, for pagination. Ex. An offset of 5 means the 5 mbids will be skipped. (optional) (default to 25)

    try:
        # Get feedback given by user 'user_name'.
        api_response = api_instance.feedback_given_by(user_name, rating=rating, count=count, offset=offset)
        print("The response of LbRecommendationsApi->feedback_given_by:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecommendationsApi->feedback_given_by: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**| The MusicBrainz ID of the user whose timeline is being requested. | 
 **rating** | **str**| Optional, refer to db/model/recommendation_feedback.py for allowed rating values. | [optional] 
 **count** | **int**| Optional, number of recording mbids to return. | [optional] [default to 25]
 **offset** | **int**| Optional, number of mbids to skip from the beginning, for pagination. Ex. An offset of 5 means the 5 mbids will be skipped. | [optional] [default to 25]

### Return type

[**FeedbackGivenBy**](FeedbackGivenBy.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**204** | Recommendations for the user haven&#39;t been generated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recording_recommendations**
> RecordingRecommendations recording_recommendations(user_name, count=count, offset=offset)

Get recommendations sorted on rating and ratings for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.recording_recommendations import RecordingRecommendations
from pylbz.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.listenbrainz.org
# See configuration.py for a list of all supported configuration parameters.
configuration = pylbz.Configuration(
    host = "https://api.listenbrainz.org"
)


# Enter a context with an instance of the API client
with pylbz.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pylbz.LbRecommendationsApi(api_client)
    user_name = 'user_name_example' # str | The MusicBrainz ID of the user whose timeline is being requested.
    count = 25 # int | Optional, number of recording mbids to return. (optional) (default to 25)
    offset = 25 # int | Optional, number of mbids to skip from the beginning, for pagination. Ex. An offset of 5 means the 5 mbids will be skipped. (optional) (default to 25)

    try:
        # Get recommendations sorted on rating and ratings for user 'user_name'.
        api_response = api_instance.recording_recommendations(user_name, count=count, offset=offset)
        print("The response of LbRecommendationsApi->recording_recommendations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecommendationsApi->recording_recommendations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**| The MusicBrainz ID of the user whose timeline is being requested. | 
 **count** | **int**| Optional, number of recording mbids to return. | [optional] [default to 25]
 **offset** | **int**| Optional, number of mbids to skip from the beginning, for pagination. Ex. An offset of 5 means the 5 mbids will be skipped. | [optional] [default to 25]

### Return type

[**RecordingRecommendations**](RecordingRecommendations.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful query, you have data! |  -  |
**204** | Recommendations for the user haven&#39;t been generated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recordings_feedback_given_by**
> RecordingsFeedbackGivenBy recordings_feedback_given_by(user_name, mbids)

Get feedback given by user 'user_name' for the list of recordings supplied.

### Example


```python
import pylbz
from pylbz.models.recordings_feedback_given_by import RecordingsFeedbackGivenBy
from pylbz.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.listenbrainz.org
# See configuration.py for a list of all supported configuration parameters.
configuration = pylbz.Configuration(
    host = "https://api.listenbrainz.org"
)


# Enter a context with an instance of the API client
with pylbz.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pylbz.LbRecommendationsApi(api_client)
    user_name = 'user_name_example' # str | The MusicBrainz ID of the user whose timeline is being requested.
    mbids = ['mbids_example'] # List[str] | Comma separated list of recording_mbids for which feedback records are to be fetched.

    try:
        # Get feedback given by user 'user_name' for the list of recordings supplied.
        api_response = api_instance.recordings_feedback_given_by(user_name, mbids)
        print("The response of LbRecommendationsApi->recordings_feedback_given_by:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecommendationsApi->recordings_feedback_given_by: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**| The MusicBrainz ID of the user whose timeline is being requested. | 
 **mbids** | [**List[str]**](str.md)| Comma separated list of recording_mbids for which feedback records are to be fetched. | 

### Return type

[**RecordingsFeedbackGivenBy**](RecordingsFeedbackGivenBy.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_feedback**
> submit_feedback(submit_feedback_request)

Submit recommendation feedback. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one feedback in the payload.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.submit_feedback_request import SubmitFeedbackRequest
from pylbz.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.listenbrainz.org
# See configuration.py for a list of all supported configuration parameters.
configuration = pylbz.Configuration(
    host = "https://api.listenbrainz.org"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pylbz.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pylbz.LbRecommendationsApi(api_client)
    submit_feedback_request = pylbz.SubmitFeedbackRequest() # SubmitFeedbackRequest | 

    try:
        # Submit recommendation feedback. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one feedback in the payload.
        api_instance.submit_feedback(submit_feedback_request)
    except Exception as e:
        print("Exception when calling LbRecommendationsApi->submit_feedback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **submit_feedback_request** | [**SubmitFeedbackRequest**](SubmitFeedbackRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Feedback accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

