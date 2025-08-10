# pylbz.LbRecordingsApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_feedback**](LbRecordingsApi.md#get_feedback) | **GET** /1/feedback/user/{user_name}/get-feedback | Get feedback given by user &#39;user_name&#39;. The format for the JSON returned is defined in our Feedback JSON Documentation.  If the optional argument score is not given, this endpoint will return all the feedback submitted by the user. Otherwise filters the feedback to be returned by score.
[**get_feedback_for_recordings**](LbRecordingsApi.md#get_feedback_for_recordings) | **GET** /1/feedback/user/{user_name}/get-feedback-for-recordings | Get feedback given by user user_name for the list of recordings supplied.
[**get_feedback_mbid**](LbRecordingsApi.md#get_feedback_mbid) | **GET** /1/feedback/recording/{recording_mbid}/get-feedback-mbid | Get feedback for recording with given recording_mbid.
[**get_feedback_msid**](LbRecordingsApi.md#get_feedback_msid) | **GET** /1/feedback/user/{recording_msid}/get-feedback | Get feedback for recording with given recording_msid.
[**get_pins**](LbRecordingsApi.md#get_pins) | **GET** /1/{user_name}/pins | Get a list of all recordings ever pinned by a user with given user_name in descending order of the time they were originally pinned.
[**get_pins_current**](LbRecordingsApi.md#get_pins_current) | **GET** /1/{user_name}/pins/current | Get the currently pinned recording by a user with given user_name.
[**get_pins_following**](LbRecordingsApi.md#get_pins_following) | **GET** /1/{user_name}/pins/following | Get a list containing the active pinned recordings for all users in a user&#39;s user_name following list. The returned pinned recordings are sorted in descending order of the time they were pinned.
[**pin**](LbRecordingsApi.md#pin) | **POST** /1/pin | Pin a recording for user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header! Each request should contain only one pinned recording item in the payload.
[**pin_delete**](LbRecordingsApi.md#pin_delete) | **POST** /1/pin/delete/{row_id} | Deletes the pinned recording with given row_id from the server. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header!
[**recording_feedback**](LbRecordingsApi.md#recording_feedback) | **POST** /1/feedback/recording-feedback | Submit recording feedback (love/hate) to the server. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one feedback in the payload.
[**unpin**](LbRecordingsApi.md#unpin) | **POST** /1/unpin | Unpins the currently active pinned recording for the user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header!
[**update_pin**](LbRecordingsApi.md#update_pin) | **POST** /1/pin/update/{row_id} | Updates the blurb content of a pinned recording for the user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header! Each request should contain only one pinned recording item in the payload.


# **get_feedback**
> FeedbackResponse get_feedback(user_name, score=score, count=count, offset=offset, metadata=metadata)

Get feedback given by user 'user_name'. The format for the JSON returned is defined in our Feedback JSON Documentation.  If the optional argument score is not given, this endpoint will return all the feedback submitted by the user. Otherwise filters the feedback to be returned by score.

### Example


```python
import pylbz
from pylbz.models.feedback_response import FeedbackResponse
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    user_name = 'user_name_example' # str | 
    score = 56 # int |  (optional)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    metadata = 'metadata_example' # str |  (optional)

    try:
        # Get feedback given by user 'user_name'. The format for the JSON returned is defined in our Feedback JSON Documentation.  If the optional argument score is not given, this endpoint will return all the feedback submitted by the user. Otherwise filters the feedback to be returned by score.
        api_response = api_instance.get_feedback(user_name, score=score, count=count, offset=offset, metadata=metadata)
        print("The response of LbRecordingsApi->get_feedback:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_feedback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **score** | **int**|  | [optional] 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **metadata** | **str**|  | [optional] 

### Return type

[**FeedbackResponse**](FeedbackResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_feedback_for_recordings**
> FeedbackResponse get_feedback_for_recordings(user_name, recording_msids=recording_msids, recording_mbids=recording_mbids)

Get feedback given by user user_name for the list of recordings supplied.

### Example


```python
import pylbz
from pylbz.models.feedback_response import FeedbackResponse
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    user_name = 'user_name_example' # str | 
    recording_msids = ['recording_msids_example'] # List[str] | Comma separated list of recording_msids for which feedback records are to be fetched. (optional)
    recording_mbids = ['recording_mbids_example'] # List[str] | Comma separated list of recording_mbids for which feedback records are to be fetched. (optional)

    try:
        # Get feedback given by user user_name for the list of recordings supplied.
        api_response = api_instance.get_feedback_for_recordings(user_name, recording_msids=recording_msids, recording_mbids=recording_mbids)
        print("The response of LbRecordingsApi->get_feedback_for_recordings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_feedback_for_recordings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **recording_msids** | [**List[str]**](str.md)| Comma separated list of recording_msids for which feedback records are to be fetched. | [optional] 
 **recording_mbids** | [**List[str]**](str.md)| Comma separated list of recording_mbids for which feedback records are to be fetched. | [optional] 

### Return type

[**FeedbackResponse**](FeedbackResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_feedback_mbid**
> FeedbackResponse get_feedback_mbid(recording_mbid, score=score, count=count, offset=offset)

Get feedback for recording with given recording_mbid.

### Example


```python
import pylbz
from pylbz.models.feedback_response import FeedbackResponse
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    recording_mbid = 'recording_mbid_example' # str | 
    score = 56 # int |  (optional)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get feedback for recording with given recording_mbid.
        api_response = api_instance.get_feedback_mbid(recording_mbid, score=score, count=count, offset=offset)
        print("The response of LbRecordingsApi->get_feedback_mbid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_feedback_mbid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording_mbid** | **str**|  | 
 **score** | **int**|  | [optional] 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**FeedbackResponse**](FeedbackResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_feedback_msid**
> FeedbackResponse get_feedback_msid(recording_msid, score=score, count=count, offset=offset)

Get feedback for recording with given recording_msid.

### Example


```python
import pylbz
from pylbz.models.feedback_response import FeedbackResponse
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    recording_msid = 'recording_msid_example' # str | 
    score = 56 # int |  (optional)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get feedback for recording with given recording_msid.
        api_response = api_instance.get_feedback_msid(recording_msid, score=score, count=count, offset=offset)
        print("The response of LbRecordingsApi->get_feedback_msid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_feedback_msid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording_msid** | **str**|  | 
 **score** | **int**|  | [optional] 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**FeedbackResponse**](FeedbackResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_pins**
> GetPins get_pins(user_name, count=count, offset=offset)

Get a list of all recordings ever pinned by a user with given user_name in descending order of the time they were originally pinned.

### Example


```python
import pylbz
from pylbz.models.get_pins import GetPins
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    user_name = 'user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get a list of all recordings ever pinned by a user with given user_name in descending order of the time they were originally pinned.
        api_response = api_instance.get_pins(user_name, count=count, offset=offset)
        print("The response of LbRecordingsApi->get_pins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_pins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**GetPins**](GetPins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid query parameters, see error message for details. |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_pins_current**
> GetPinsCurrent200Response get_pins_current(user_name)

Get the currently pinned recording by a user with given user_name.

### Example


```python
import pylbz
from pylbz.models.get_pins_current200_response import GetPinsCurrent200Response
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    user_name = 'user_name_example' # str | 

    try:
        # Get the currently pinned recording by a user with given user_name.
        api_response = api_instance.get_pins_current(user_name)
        print("The response of LbRecordingsApi->get_pins_current:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_pins_current: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 

### Return type

[**GetPinsCurrent200Response**](GetPinsCurrent200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid query parameters, see error message for details. |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_pins_following**
> GetPins get_pins_following(user_name, count=count, offset=offset)

Get a list containing the active pinned recordings for all users in a user's user_name following list. The returned pinned recordings are sorted in descending order of the time they were pinned.

### Example


```python
import pylbz
from pylbz.models.get_pins import GetPins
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    user_name = 'user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get a list containing the active pinned recordings for all users in a user's user_name following list. The returned pinned recordings are sorted in descending order of the time they were pinned.
        api_response = api_instance.get_pins_following(user_name, count=count, offset=offset)
        print("The response of LbRecordingsApi->get_pins_following:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->get_pins_following: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**GetPins**](GetPins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid query parameters, see error message for details. |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pin**
> Pin200Response pin(pin_request)

Pin a recording for user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header! Each request should contain only one pinned recording item in the payload.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.pin200_response import Pin200Response
from pylbz.models.pin_request import PinRequest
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    pin_request = pylbz.PinRequest() # PinRequest | 

    try:
        # Pin a recording for user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header! Each request should contain only one pinned recording item in the payload.
        api_response = api_instance.pin(pin_request)
        print("The response of LbRecordingsApi->pin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->pin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pin_request** | [**PinRequest**](PinRequest.md)|  | 

### Return type

[**Pin200Response**](Pin200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Feedback accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pin_delete**
> pin_delete(row_id)

Deletes the pinned recording with given row_id from the server. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header!

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    row_id = 56 # int | 

    try:
        # Deletes the pinned recording with given row_id from the server. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header!
        api_instance.pin_delete(row_id)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->pin_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **row_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recording unpinned. |  -  |
**401** | Invalid authorization. |  -  |
**404** | The requested row_id for the user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recording_feedback**
> recording_feedback(recording_feedback_request)

Submit recording feedback (love/hate) to the server. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one feedback in the payload.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.recording_feedback_request import RecordingFeedbackRequest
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    recording_feedback_request = pylbz.RecordingFeedbackRequest() # RecordingFeedbackRequest | 

    try:
        # Submit recording feedback (love/hate) to the server. A user token (found on https://listenbrainz.org/settings/ ) must be provided in the Authorization header! Each request should contain only one feedback in the payload.
        api_instance.recording_feedback(recording_feedback_request)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->recording_feedback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording_feedback_request** | [**RecordingFeedbackRequest**](RecordingFeedbackRequest.md)|  | 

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

# **unpin**
> unpin()

Unpins the currently active pinned recording for the user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header!

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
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
    api_instance = pylbz.LbRecordingsApi(api_client)

    try:
        # Unpins the currently active pinned recording for the user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header!
        api_instance.unpin()
    except Exception as e:
        print("Exception when calling LbRecordingsApi->unpin: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recording unpinned. |  -  |
**401** | Invalid authorization. |  -  |
**404** | Could not find the active recording to unpin for the user. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_pin**
> update_pin(row_id, update_pin_request)

Updates the blurb content of a pinned recording for the user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header! Each request should contain only one pinned recording item in the payload.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.update_pin_request import UpdatePinRequest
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
    api_instance = pylbz.LbRecordingsApi(api_client)
    row_id = 56 # int | 
    update_pin_request = pylbz.UpdatePinRequest() # UpdatePinRequest | 

    try:
        # Updates the blurb content of a pinned recording for the user. A user token (found on https://listenbrainz.org/settings/) must be provided in the Authorization header! Each request should contain only one pinned recording item in the payload.
        api_instance.update_pin(row_id, update_pin_request)
    except Exception as e:
        print("Exception when calling LbRecordingsApi->update_pin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **row_id** | **int**|  | 
 **update_pin_request** | [**UpdatePinRequest**](UpdatePinRequest.md)|  | 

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

