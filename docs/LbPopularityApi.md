# pylbz.LbPopularityApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**artist**](LbPopularityApi.md#artist) | **POST** /1/popularity/artist | Get the total listen count and total unique listeners count for a given artist.  A JSON document with a list of artists and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
[**recording**](LbPopularityApi.md#recording) | **POST** /1/popularity/recording | Get the total listen count and total unique listeners count for a given recording.  A JSON document with a list of recording_mbids and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
[**release**](LbPopularityApi.md#release) | **POST** /1/popularity/release | Get the total listen count and total unique listeners count for a given release.  A JSON document with a list of releases and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
[**release_group**](LbPopularityApi.md#release_group) | **POST** /1/popularity/release-group | Get the total listen count and total unique listeners count for a given release group.  A JSON document with a list of release groups and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
[**top_recordings_for_artist**](LbPopularityApi.md#top_recordings_for_artist) | **GET** /1/popularity/top-recordings-for-artist/{artist_mbid} | Get a list of all recordings ever pinned by a user with given user_name in descending order of the time they were originally pinned.
[**top_release_group_for_artist**](LbPopularityApi.md#top_release_group_for_artist) | **GET** /1/popularity/top-release-groups-for-artist/{artist_mbid} | Get the top release groups by listen count for a given artist.


# **artist**
> List[Artist200ResponseInner] artist(artist_request)

Get the total listen count and total unique listeners count for a given artist.  A JSON document with a list of artists and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.

### Example


```python
import pylbz
from pylbz.models.artist200_response_inner import Artist200ResponseInner
from pylbz.models.artist_request import ArtistRequest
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
    api_instance = pylbz.LbPopularityApi(api_client)
    artist_request = pylbz.ArtistRequest() # ArtistRequest | 

    try:
        # Get the total listen count and total unique listeners count for a given artist.  A JSON document with a list of artists and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
        api_response = api_instance.artist(artist_request)
        print("The response of LbPopularityApi->artist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPopularityApi->artist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artist_request** | [**ArtistRequest**](ArtistRequest.md)|  | 

### Return type

[**List[Artist200ResponseInner]**](Artist200ResponseInner.md)

### Authorization

No authorization required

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

# **recording**
> List[Recording200ResponseInner] recording(recording_request)

Get the total listen count and total unique listeners count for a given recording.  A JSON document with a list of recording_mbids and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.

### Example


```python
import pylbz
from pylbz.models.recording200_response_inner import Recording200ResponseInner
from pylbz.models.recording_request import RecordingRequest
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
    api_instance = pylbz.LbPopularityApi(api_client)
    recording_request = pylbz.RecordingRequest() # RecordingRequest | 

    try:
        # Get the total listen count and total unique listeners count for a given recording.  A JSON document with a list of recording_mbids and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
        api_response = api_instance.recording(recording_request)
        print("The response of LbPopularityApi->recording:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPopularityApi->recording: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording_request** | [**RecordingRequest**](RecordingRequest.md)|  | 

### Return type

[**List[Recording200ResponseInner]**](Recording200ResponseInner.md)

### Authorization

No authorization required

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

# **release**
> List[Release200ResponseInner] release(release_request)

Get the total listen count and total unique listeners count for a given release.  A JSON document with a list of releases and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.

### Example


```python
import pylbz
from pylbz.models.release200_response_inner import Release200ResponseInner
from pylbz.models.release_request import ReleaseRequest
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
    api_instance = pylbz.LbPopularityApi(api_client)
    release_request = pylbz.ReleaseRequest() # ReleaseRequest | 

    try:
        # Get the total listen count and total unique listeners count for a given release.  A JSON document with a list of releases and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
        api_response = api_instance.release(release_request)
        print("The response of LbPopularityApi->release:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPopularityApi->release: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_request** | [**ReleaseRequest**](ReleaseRequest.md)|  | 

### Return type

[**List[Release200ResponseInner]**](Release200ResponseInner.md)

### Authorization

No authorization required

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

# **release_group**
> List[ReleaseGroup200ResponseInner] release_group(release_group_request)

Get the total listen count and total unique listeners count for a given release group.  A JSON document with a list of release groups and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.

### Example


```python
import pylbz
from pylbz.models.release_group200_response_inner import ReleaseGroup200ResponseInner
from pylbz.models.release_group_request import ReleaseGroupRequest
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
    api_instance = pylbz.LbPopularityApi(api_client)
    release_group_request = pylbz.ReleaseGroupRequest() # ReleaseGroupRequest | 

    try:
        # Get the total listen count and total unique listeners count for a given release group.  A JSON document with a list of release groups and inc string must be POSTed. Up to MAX_ITEMS_PER_GET items can be requested at once.
        api_response = api_instance.release_group(release_group_request)
        print("The response of LbPopularityApi->release_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPopularityApi->release_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_group_request** | [**ReleaseGroupRequest**](ReleaseGroupRequest.md)|  | 

### Return type

[**List[ReleaseGroup200ResponseInner]**](ReleaseGroup200ResponseInner.md)

### Authorization

No authorization required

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

# **top_recordings_for_artist**
> List[TopRecordingsForArtistInner] top_recordings_for_artist(artist_mbid)

Get a list of all recordings ever pinned by a user with given user_name in descending order of the time they were originally pinned.

### Example


```python
import pylbz
from pylbz.models.top_recordings_for_artist_inner import TopRecordingsForArtistInner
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
    api_instance = pylbz.LbPopularityApi(api_client)
    artist_mbid = 'artist_mbid_example' # str | 

    try:
        # Get a list of all recordings ever pinned by a user with given user_name in descending order of the time they were originally pinned.
        api_response = api_instance.top_recordings_for_artist(artist_mbid)
        print("The response of LbPopularityApi->top_recordings_for_artist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPopularityApi->top_recordings_for_artist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artist_mbid** | **str**|  | 

### Return type

[**List[TopRecordingsForArtistInner]**](TopRecordingsForArtistInner.md)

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

# **top_release_group_for_artist**
> List[TopReleaseGroupsForArtistInner] top_release_group_for_artist(artist_mbid)

Get the top release groups by listen count for a given artist.

### Example


```python
import pylbz
from pylbz.models.top_release_groups_for_artist_inner import TopReleaseGroupsForArtistInner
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
    api_instance = pylbz.LbPopularityApi(api_client)
    artist_mbid = 'artist_mbid_example' # str | 

    try:
        # Get the top release groups by listen count for a given artist.
        api_response = api_instance.top_release_group_for_artist(artist_mbid)
        print("The response of LbPopularityApi->top_release_group_for_artist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPopularityApi->top_release_group_for_artist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artist_mbid** | **str**|  | 

### Return type

[**List[TopReleaseGroupsForArtistInner]**](TopReleaseGroupsForArtistInner.md)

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

