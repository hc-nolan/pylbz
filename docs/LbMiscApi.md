# pylbz.LbMiscApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**color**](LbMiscApi.md#color) | **GET** /1/explore/color/{color} | Fetch a list of releases that have cover art that has a predominant color that is close to the given color.
[**fresh_releases**](LbMiscApi.md#fresh_releases) | **GET** /1/explore/fresh-releases/ | This endpoint fetches upcoming and recently released (fresh) releases.
[**get_dump_info**](LbMiscApi.md#get_dump_info) | **GET** /1/status/get-dump-info | Get information about ListenBrainz data dumps. You need to pass the id parameter in a GET request to get data about that particular dump.
[**lb_radio**](LbMiscApi.md#lb_radio) | **GET** /1/explore/lb-radio | Generate a playlist with LB Radio.


# **color**
> Color color(color)

Fetch a list of releases that have cover art that has a predominant color that is close to the given color.

### Example


```python
import pylbz
from pylbz.models.color import Color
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
    api_instance = pylbz.LbMiscApi(api_client)
    color = 'color_example' # str | Color must be a 6 digit hex color code.

    try:
        # Fetch a list of releases that have cover art that has a predominant color that is close to the given color.
        api_response = api_instance.color(color)
        print("The response of LbMiscApi->color:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMiscApi->color: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **color** | **str**| Color must be a 6 digit hex color code. | 

### Return type

[**Color**](Color.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fresh_releases**
> FreshReleases fresh_releases(release_date=release_date, days=days, sort=sort, past=past, future=future)

This endpoint fetches upcoming and recently released (fresh) releases.

### Example


```python
import pylbz
from pylbz.models.fresh_releases import FreshReleases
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
    api_instance = pylbz.LbMiscApi(api_client)
    release_date = 'release_date_example' # str | Fresh releases will be shown around this pivot date. Must be in YYYY-MM-DD format. (optional)
    days = 56 # int | The number of days of fresh releases to show. Max 90 days. (optional)
    sort = release_name # str | The sort order of the results. (optional) (default to release_name)
    past = True # bool | Whether to show releases in the past. (optional) (default to True)
    future = True # bool | Whether to show releases in the future. (optional) (default to True)

    try:
        # This endpoint fetches upcoming and recently released (fresh) releases.
        api_response = api_instance.fresh_releases(release_date=release_date, days=days, sort=sort, past=past, future=future)
        print("The response of LbMiscApi->fresh_releases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMiscApi->fresh_releases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_date** | **str**| Fresh releases will be shown around this pivot date. Must be in YYYY-MM-DD format. | [optional] 
 **days** | **int**| The number of days of fresh releases to show. Max 90 days. | [optional] 
 **sort** | **str**| The sort order of the results. | [optional] [default to release_name]
 **past** | **bool**| Whether to show releases in the past. | [optional] [default to True]
 **future** | **bool**| Whether to show releases in the future. | [optional] [default to True]

### Return type

[**FreshReleases**](FreshReleases.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid date or number of days passed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_dump_info**
> GetDumpInfo get_dump_info(id=id)

Get information about ListenBrainz data dumps. You need to pass the id parameter in a GET request to get data about that particular dump.

### Example


```python
import pylbz
from pylbz.models.get_dump_info import GetDumpInfo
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
    api_instance = pylbz.LbMiscApi(api_client)
    id = 56 # int | Integer specifying the ID of the dump, if not provided, the endpoint returns information about the latest data dump. (optional)

    try:
        # Get information about ListenBrainz data dumps. You need to pass the id parameter in a GET request to get data about that particular dump.
        api_response = api_instance.get_dump_info(id=id)
        print("The response of LbMiscApi->get_dump_info:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMiscApi->get_dump_info: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Integer specifying the ID of the dump, if not provided, the endpoint returns information about the latest data dump. | [optional] 

### Return type

[**GetDumpInfo**](GetDumpInfo.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. |  -  |
**400** | You did not provide a valid dump ID. See error message for details. |  -  |
**404** | Dump with given ID does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **lb_radio**
> LbRadio lb_radio(prompt, mode)

Generate a playlist with LB Radio.

### Example


```python
import pylbz
from pylbz.models.lb_radio import LbRadio
from pylbz.models.mode import Mode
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
    api_instance = pylbz.LbMiscApi(api_client)
    prompt = 'prompt_example' # str | The LB Radio prompt from which to generate playlists.
    mode = pylbz.Mode() # Mode | The mode that LB radio should use. Must be easy, medium or hard.

    try:
        # Generate a playlist with LB Radio.
        api_response = api_instance.lb_radio(prompt, mode)
        print("The response of LbMiscApi->lb_radio:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMiscApi->lb_radio: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt** | **str**| The LB Radio prompt from which to generate playlists. | 
 **mode** | [**Mode**](.md)| The mode that LB radio should use. Must be easy, medium or hard. | 

### Return type

[**LbRadio**](LbRadio.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

