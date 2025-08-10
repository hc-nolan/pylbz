# pylbz.LbMetadataApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**artist_metadata**](LbMetadataApi.md#artist_metadata) | **GET** /1/metadata/artist/ | This endpoint takes in a list of artist_mbids and returns an array of dicts that contain recording metadata suitable for showing in a context that requires as much detail about a recording and the artist. Using the inc parameter, you can control which portions of metadata to fetch.
[**get_manual_mapping**](LbMetadataApi.md#get_manual_mapping) | **GET** /1/metadata/get_manual_mapping/ | Get the manual mapping of a recording messybrainz ID that a user added.
[**lookup**](LbMetadataApi.md#lookup) | **GET** /1/metadata/lookup/ | This endpoint looks up mbid metadata for the given artist, recording and optionally a release name. The total number of characters in the artist name, recording name and release name query arguments should be less than or equal to MAX_MAPPING_QUERY_LENGTH.
[**recording_metadata**](LbMetadataApi.md#recording_metadata) | **GET** /1/metadata/recording/ | This endpoint takes in a list of recording_mbids and returns an array of dicts that contain recording metadata suitable for showing in a context that requires as much detail about a recording and the artist. Using the inc parameter, you can control which portions of metadata to fetch.
[**release_group_metadata**](LbMetadataApi.md#release_group_metadata) | **GET** /1/metadata/release_group/ | This endpoint takes in a list of release_group_mbids and returns an array of dicts that contain release_group metadata suitable for showing in a context that requires as much detail about a release_group and the artist. Using the inc parameter, you can control which portions of metadata to fetch.
[**submit_manual_mapping**](LbMetadataApi.md#submit_manual_mapping) | **POST** /1/metadata/submit_manual_mapping/ | Submit a manual mapping of a recording messybrainz ID to a musicbrainz recording id.


# **artist_metadata**
> List[ArtistMetadata] artist_metadata(artist_mbids, inc)

This endpoint takes in a list of artist_mbids and returns an array of dicts that contain recording metadata suitable for showing in a context that requires as much detail about a recording and the artist. Using the inc parameter, you can control which portions of metadata to fetch.

### Example


```python
import pylbz
from pylbz.models.artist_metadata import ArtistMetadata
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
    api_instance = pylbz.LbMetadataApi(api_client)
    artist_mbids = ['artist_mbids_example'] # List[str] | A comma separated list of recording_mbids.
    inc = 'inc_example' # str | A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you're interested in fetching. We encourage users to only fetch the data they plan to consume.

    try:
        # This endpoint takes in a list of artist_mbids and returns an array of dicts that contain recording metadata suitable for showing in a context that requires as much detail about a recording and the artist. Using the inc parameter, you can control which portions of metadata to fetch.
        api_response = api_instance.artist_metadata(artist_mbids, inc)
        print("The response of LbMetadataApi->artist_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMetadataApi->artist_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artist_mbids** | [**List[str]**](str.md)| A comma separated list of recording_mbids. | 
 **inc** | **str**| A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you&#39;re interested in fetching. We encourage users to only fetch the data they plan to consume. | 

### Return type

[**List[ArtistMetadata]**](ArtistMetadata.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid arguments. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_manual_mapping**
> GetManualMapping get_manual_mapping(recording_msid)

Get the manual mapping of a recording messybrainz ID that a user added.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.get_manual_mapping import GetManualMapping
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
    api_instance = pylbz.LbMetadataApi(api_client)
    recording_msid = 'recording_msid_example' # str | 

    try:
        # Get the manual mapping of a recording messybrainz ID that a user added.
        api_response = api_instance.get_manual_mapping(recording_msid)
        print("The response of LbMetadataApi->get_manual_mapping:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMetadataApi->get_manual_mapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording_msid** | **str**|  | 

### Return type

[**GetManualMapping**](GetManualMapping.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**404** | No such mapping for this user/recording msid. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **lookup**
> Lookup lookup(artist_name, recording_name, metadata, inc, release_name=release_name)

This endpoint looks up mbid metadata for the given artist, recording and optionally a release name. The total number of characters in the artist name, recording name and release name query arguments should be less than or equal to MAX_MAPPING_QUERY_LENGTH.

### Example


```python
import pylbz
from pylbz.models.lookup import Lookup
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
    api_instance = pylbz.LbMetadataApi(api_client)
    artist_name = 'artist_name_example' # str | Artist name of the listen.
    recording_name = 'recording_name_example' # str | Track name of the listen.
    metadata = True # bool | Should extra metadata be also returned if a match is found, see /metadata/recording for details.
    inc = 'inc_example' # str | A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you're interested in fetching. We encourage users to only fetch the data they plan to consume.
    release_name = 'release_name_example' # str | Release name of the listen. (optional)

    try:
        # This endpoint looks up mbid metadata for the given artist, recording and optionally a release name. The total number of characters in the artist name, recording name and release name query arguments should be less than or equal to MAX_MAPPING_QUERY_LENGTH.
        api_response = api_instance.lookup(artist_name, recording_name, metadata, inc, release_name=release_name)
        print("The response of LbMetadataApi->lookup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMetadataApi->lookup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artist_name** | **str**| Artist name of the listen. | 
 **recording_name** | **str**| Track name of the listen. | 
 **metadata** | **bool**| Should extra metadata be also returned if a match is found, see /metadata/recording for details. | 
 **inc** | **str**| A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you&#39;re interested in fetching. We encourage users to only fetch the data they plan to consume. | 
 **release_name** | **str**| Release name of the listen. | [optional] 

### Return type

[**Lookup**](Lookup.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid arguments. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recording_metadata**
> Dict[str, RecordingMetadata] recording_metadata(recording_mbids, inc)

This endpoint takes in a list of recording_mbids and returns an array of dicts that contain recording metadata suitable for showing in a context that requires as much detail about a recording and the artist. Using the inc parameter, you can control which portions of metadata to fetch.

### Example


```python
import pylbz
from pylbz.models.recording_metadata import RecordingMetadata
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
    api_instance = pylbz.LbMetadataApi(api_client)
    recording_mbids = ['recording_mbids_example'] # List[str] | A comma separated list of recording_mbids.
    inc = 'inc_example' # str | A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you're interested in fetching. We encourage users to only fetch the data they plan to consume.

    try:
        # This endpoint takes in a list of recording_mbids and returns an array of dicts that contain recording metadata suitable for showing in a context that requires as much detail about a recording and the artist. Using the inc parameter, you can control which portions of metadata to fetch.
        api_response = api_instance.recording_metadata(recording_mbids, inc)
        print("The response of LbMetadataApi->recording_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMetadataApi->recording_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording_mbids** | [**List[str]**](str.md)| A comma separated list of recording_mbids. | 
 **inc** | **str**| A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you&#39;re interested in fetching. We encourage users to only fetch the data they plan to consume. | 

### Return type

[**Dict[str, RecordingMetadata]**](RecordingMetadata.md)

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

# **release_group_metadata**
> Dict[str, ReleaseGroupMetadata] release_group_metadata(release_group_mbids, inc)

This endpoint takes in a list of release_group_mbids and returns an array of dicts that contain release_group metadata suitable for showing in a context that requires as much detail about a release_group and the artist. Using the inc parameter, you can control which portions of metadata to fetch.

### Example


```python
import pylbz
from pylbz.models.release_group_metadata import ReleaseGroupMetadata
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
    api_instance = pylbz.LbMetadataApi(api_client)
    release_group_mbids = ['release_group_mbids_example'] # List[str] | A comma separated list of release_group_mbids.
    inc = 'inc_example' # str | A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you're interested in fetching. We encourage users to only fetch the data they plan to consume.

    try:
        # This endpoint takes in a list of release_group_mbids and returns an array of dicts that contain release_group metadata suitable for showing in a context that requires as much detail about a release_group and the artist. Using the inc parameter, you can control which portions of metadata to fetch.
        api_response = api_instance.release_group_metadata(release_group_mbids, inc)
        print("The response of LbMetadataApi->release_group_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbMetadataApi->release_group_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_group_mbids** | [**List[str]**](str.md)| A comma separated list of release_group_mbids. | 
 **inc** | **str**| A space separated list of “artist”, “tag” and/or “release” to indicate which portions of metadata you&#39;re interested in fetching. We encourage users to only fetch the data they plan to consume. | 

### Return type

[**Dict[str, ReleaseGroupMetadata]**](ReleaseGroupMetadata.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_manual_mapping**
> submit_manual_mapping(submit_manual_mapping)

Submit a manual mapping of a recording messybrainz ID to a musicbrainz recording id.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.submit_manual_mapping import SubmitManualMapping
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
    api_instance = pylbz.LbMetadataApi(api_client)
    submit_manual_mapping = pylbz.SubmitManualMapping() # SubmitManualMapping | 

    try:
        # Submit a manual mapping of a recording messybrainz ID to a musicbrainz recording id.
        api_instance.submit_manual_mapping(submit_manual_mapping)
    except Exception as e:
        print("Exception when calling LbMetadataApi->submit_manual_mapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **submit_manual_mapping** | [**SubmitManualMapping**](SubmitManualMapping.md)|  | 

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
**200** | Listen(s) accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

