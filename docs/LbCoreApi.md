# pylbz.LbCoreApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_listen**](LbCoreApi.md#delete_listen) | **POST** /1/delete-listen | Delete a particular listen from a user&#39;s listen history.
[**latest_import**](LbCoreApi.md#latest_import) | **GET** /1/latest-import | Get the timestamp of the newest listen submitted by a user in previous imports to ListenBrainz.
[**lb_radio_recordings_for_artist**](LbCoreApi.md#lb_radio_recordings_for_artist) | **GET** /1/lb-radio/artist/{seed_artist_mbid} | Get recordings for use in LB radio with the given seed artist. The endpoint returns a dict of all the similar artists, including the seed artist. For each artists, there will be a list of dicts that contain recording_mbid, similar_artist_mbid and total_listen_count.
[**lb_radio_tags**](LbCoreApi.md#lb_radio_tags) | **GET** /1/lb-radio/tags | Get recordings for use in LB radio with the specified tags that match the requested criteria.
[**listen_count_for_user**](LbCoreApi.md#listen_count_for_user) | **GET** /1/user/{user_name}/listen-count | Get the number of listens for a user &#39;user_name&#39;.
[**listens_for_user**](LbCoreApi.md#listens_for_user) | **GET** /1/user/{user_name}/listens | Get listens for user &#39;user_name&#39;.
[**playing_now_for_user**](LbCoreApi.md#playing_now_for_user) | **GET** /1/user/{user_name}/playing-now | Get the listen being played right now for user &#39;user_name&#39;
[**recommendation_playlists_for_user**](LbCoreApi.md#recommendation_playlists_for_user) | **GET** /1/user/{playlist_user_name}/playlists/recommendations | Fetch recommendation playlist metadata in JSPF format without recordings for &#39;playlist_user_name&#39;. This endpoint only lists playlists that are to be shown on the listenbrainz.org recommendations pages.
[**search_playlist_for_user**](LbCoreApi.md#search_playlist_for_user) | **GET** /1/user/{playlist_user_name}/playlists/search | Search for a playlist by name for a user.
[**search_users**](LbCoreApi.md#search_users) | **GET** /1/search/users | Search a ListenBrainz-registered user.
[**services_for_user**](LbCoreApi.md#services_for_user) | **GET** /1/user/{user_name}/services | Get list of services which are connected to a given user&#39;s account.
[**similar_users_for_user**](LbCoreApi.md#similar_users_for_user) | **GET** /1/user/{user_name}/similar-users | Get the listen being played right now for user &#39;user_name&#39;.
[**similarity_of_user_for_user**](LbCoreApi.md#similarity_of_user_for_user) | **GET** /1/user/{user_name}/similar-to/{other_user_name} | Get the similarity of &#39;user_name&#39; and &#39;other_user_name&#39;, based on their listening history.
[**submit_listens**](LbCoreApi.md#submit_listens) | **POST** /1/submit-listens | Submit listens to the server.
[**validate_token**](LbCoreApi.md#validate_token) | **GET** /1/validate-token | Check whether a User Token is a valid entry in the database.


# **delete_listen**
> delete_listen(delete_listen)

Delete a particular listen from a user's listen history.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.delete_listen import DeleteListen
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
    api_instance = pylbz.LbCoreApi(api_client)
    delete_listen = pylbz.DeleteListen() # DeleteListen | 

    try:
        # Delete a particular listen from a user's listen history.
        api_instance.delete_listen(delete_listen)
    except Exception as e:
        print("Exception when calling LbCoreApi->delete_listen: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delete_listen** | [**DeleteListen**](DeleteListen.md)|  | 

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
**200** | Listen deleted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **latest_import**
> LatestImport latest_import(user_name)

Get the timestamp of the newest listen submitted by a user in previous imports to ListenBrainz.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.latest_import import LatestImport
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | The MusicBrainz ID of the user whose data is needed.

    try:
        # Get the timestamp of the newest listen submitted by a user in previous imports to ListenBrainz.
        api_response = api_instance.latest_import(user_name)
        print("The response of LbCoreApi->latest_import:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->latest_import: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**| The MusicBrainz ID of the user whose data is needed. | 

### Return type

[**LatestImport**](LatestImport.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **lb_radio_recordings_for_artist**
> Dict[str, List[LbRadioRecordingsForArtistValueInner]] lb_radio_recordings_for_artist(seed_artist_mbid, mode, max_similar_artists, max_recordings_per_artist, pop_begin, pop_end)

Get recordings for use in LB radio with the given seed artist. The endpoint returns a dict of all the similar artists, including the seed artist. For each artists, there will be a list of dicts that contain recording_mbid, similar_artist_mbid and total_listen_count.

### Example


```python
import pylbz
from pylbz.models.lb_radio_recordings_for_artist_value_inner import LbRadioRecordingsForArtistValueInner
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
    api_instance = pylbz.LbCoreApi(api_client)
    seed_artist_mbid = 'seed_artist_mbid_example' # str | 
    mode = pylbz.Mode() # Mode | The mode that LB radio should use. Must be easy, medium or hard.
    max_similar_artists = 56 # int | The maximum number of similar artists to return recordings for.
    max_recordings_per_artist = 56 # int | The maximum number of recordings to return for each artist. If there are aren’t enough recordings, all available recordings will be returned.
    pop_begin = 56 # int | Popularity range percentage lower bound. A popularity range is given to narrow down the recordings into a smaller target group. The most popular recording(s) on LB have a pop percent of 100. The least popular recordings have a score of 0. This range is not coupled to the specified mode, but the mode would often determine the popularity range, so that less popular recordings can be returned on the medium and harder modes.
    pop_end = 56 # int | Popularity range percentage upper bound.

    try:
        # Get recordings for use in LB radio with the given seed artist. The endpoint returns a dict of all the similar artists, including the seed artist. For each artists, there will be a list of dicts that contain recording_mbid, similar_artist_mbid and total_listen_count.
        api_response = api_instance.lb_radio_recordings_for_artist(seed_artist_mbid, mode, max_similar_artists, max_recordings_per_artist, pop_begin, pop_end)
        print("The response of LbCoreApi->lb_radio_recordings_for_artist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->lb_radio_recordings_for_artist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **seed_artist_mbid** | **str**|  | 
 **mode** | [**Mode**](.md)| The mode that LB radio should use. Must be easy, medium or hard. | 
 **max_similar_artists** | **int**| The maximum number of similar artists to return recordings for. | 
 **max_recordings_per_artist** | **int**| The maximum number of recordings to return for each artist. If there are aren’t enough recordings, all available recordings will be returned. | 
 **pop_begin** | **int**| Popularity range percentage lower bound. A popularity range is given to narrow down the recordings into a smaller target group. The most popular recording(s) on LB have a pop percent of 100. The least popular recordings have a score of 0. This range is not coupled to the specified mode, but the mode would often determine the popularity range, so that less popular recordings can be returned on the medium and harder modes. | 
 **pop_end** | **int**| Popularity range percentage upper bound. | 

### Return type

**Dict[str, List[LbRadioRecordingsForArtistValueInner]]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid or missing param in request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **lb_radio_tags**
> List[LbRadioTagsInner] lb_radio_tags(tag, pop_begin, pop_end, count, operator=operator)

Get recordings for use in LB radio with the specified tags that match the requested criteria.

### Example


```python
import pylbz
from pylbz.models.lb_radio_tags_inner import LbRadioTagsInner
from pylbz.models.operator import Operator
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
    api_instance = pylbz.LbCoreApi(api_client)
    tag = 'tag_example' # str | The MusicBrainz tag to fetch recordings for, this parameter can be specified multiple times. if more than one tag is specified, the operator param should also be specified.
    pop_begin = 56 # int | Popularity range percentage lower bound. A popularity range is given to narrow down the recordings into a smaller target group. The most popular recording(s) on LB have a pop percent of 100. The least popular recordings have a score of 0. This range is not coupled to the specified mode, but the mode would often determine the popularity range, so that less popular recordings can be returned on the medium and harder modes.
    pop_end = 56 # int | Popularity range percentage upper bound.
    count = 25 # int | Optional, number of listens to return. (default to 25)
    operator = pylbz.Operator() # Operator | Specify AND to retrieve recordings that have all the tags, otherwise specify OR to retrieve recordings that have any one of the tags. (optional)

    try:
        # Get recordings for use in LB radio with the specified tags that match the requested criteria.
        api_response = api_instance.lb_radio_tags(tag, pop_begin, pop_end, count, operator=operator)
        print("The response of LbCoreApi->lb_radio_tags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->lb_radio_tags: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tag** | **str**| The MusicBrainz tag to fetch recordings for, this parameter can be specified multiple times. if more than one tag is specified, the operator param should also be specified. | 
 **pop_begin** | **int**| Popularity range percentage lower bound. A popularity range is given to narrow down the recordings into a smaller target group. The most popular recording(s) on LB have a pop percent of 100. The least popular recordings have a score of 0. This range is not coupled to the specified mode, but the mode would often determine the popularity range, so that less popular recordings can be returned on the medium and harder modes. | 
 **pop_end** | **int**| Popularity range percentage upper bound. | 
 **count** | **int**| Optional, number of listens to return. | [default to 25]
 **operator** | [**Operator**](.md)| Specify AND to retrieve recordings that have all the tags, otherwise specify OR to retrieve recordings that have any one of the tags. | [optional] 

### Return type

[**List[LbRadioTagsInner]**](LbRadioTagsInner.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**400** | Invalid or missing param in request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listen_count_for_user**
> ListenCountForUser listen_count_for_user(user_name)

Get the number of listens for a user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.listen_count_for_user import ListenCountForUser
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | 

    try:
        # Get the number of listens for a user 'user_name'.
        api_response = api_instance.listen_count_for_user(user_name)
        print("The response of LbCoreApi->listen_count_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->listen_count_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 

### Return type

[**ListenCountForUser**](ListenCountForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have listen counts! |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listens_for_user**
> ListensForUser listens_for_user(user_name, max_ts=max_ts, min_ts=min_ts, count=count)

Get listens for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.listens_for_user import ListensForUser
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | 
    max_ts = 56 # int | If you specify a 'max_ts' timestamp, listens with listened_at less than (but not including) this value will be returned. (optional)
    min_ts = 56 # int | If you specify a 'min_ts' timestamp, listens with listened_at greater than (but not including) this value will be returned. (optional)
    count = 25 # int | Optional, number of listens to return. (optional) (default to 25)

    try:
        # Get listens for user 'user_name'.
        api_response = api_instance.listens_for_user(user_name, max_ts=max_ts, min_ts=min_ts, count=count)
        print("The response of LbCoreApi->listens_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->listens_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **max_ts** | **int**| If you specify a &#39;max_ts&#39; timestamp, listens with listened_at less than (but not including) this value will be returned. | [optional] 
 **min_ts** | **int**| If you specify a &#39;min_ts&#39; timestamp, listens with listened_at greater than (but not including) this value will be returned. | [optional] 
 **count** | **int**| Optional, number of listens to return. | [optional] [default to 25]

### Return type

[**ListensForUser**](ListensForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **playing_now_for_user**
> PlayingNowForUser playing_now_for_user(user_name)

Get the listen being played right now for user 'user_name'

### Example


```python
import pylbz
from pylbz.models.playing_now_for_user import PlayingNowForUser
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | 

    try:
        # Get the listen being played right now for user 'user_name'
        api_response = api_instance.playing_now_for_user(user_name)
        print("The response of LbCoreApi->playing_now_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->playing_now_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 

### Return type

[**PlayingNowForUser**](PlayingNowForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recommendation_playlists_for_user**
> Playlists recommendation_playlists_for_user(playlist_user_name)

Fetch recommendation playlist metadata in JSPF format without recordings for 'playlist_user_name'. This endpoint only lists playlists that are to be shown on the listenbrainz.org recommendations pages.

### Example


```python
import pylbz
from pylbz.models.playlists import Playlists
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
    api_instance = pylbz.LbCoreApi(api_client)
    playlist_user_name = 'playlist_user_name_example' # str | 

    try:
        # Fetch recommendation playlist metadata in JSPF format without recordings for 'playlist_user_name'. This endpoint only lists playlists that are to be shown on the listenbrainz.org recommendations pages.
        api_response = api_instance.recommendation_playlists_for_user(playlist_user_name)
        print("The response of LbCoreApi->recommendation_playlists_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->recommendation_playlists_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_user_name** | **str**|  | 

### Return type

[**Playlists**](Playlists.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_playlist_for_user**
> Playlists search_playlist_for_user(playlist_user_name, query, count=count, offset=offset)

Search for a playlist by name for a user.

### Example


```python
import pylbz
from pylbz.models.playlists import Playlists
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
    api_instance = pylbz.LbCoreApi(api_client)
    playlist_user_name = 'playlist_user_name_example' # str | 
    query = 'query_example' # str | 
    count = 25 # int | The number of playlists to return (for pagination). (optional) (default to 25)
    offset = 56 # int | The offset of into the list of playlists to return (for pagination). (optional)

    try:
        # Search for a playlist by name for a user.
        api_response = api_instance.search_playlist_for_user(playlist_user_name, query, count=count, offset=offset)
        print("The response of LbCoreApi->search_playlist_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->search_playlist_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_user_name** | **str**|  | 
 **query** | **str**|  | 
 **count** | **int**| The number of playlists to return (for pagination). | [optional] [default to 25]
 **offset** | **int**| The offset of into the list of playlists to return (for pagination). | [optional] 

### Return type

[**Playlists**](Playlists.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_users**
> SearchUsers search_users(search_term)

Search a ListenBrainz-registered user.

### Example


```python
import pylbz
from pylbz.models.search_users import SearchUsers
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
    api_instance = pylbz.LbCoreApi(api_client)
    search_term = 'search_term_example' # str | Input on which search operation is to be performed.

    try:
        # Search a ListenBrainz-registered user.
        api_response = api_instance.search_users(search_term)
        print("The response of LbCoreApi->search_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->search_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_term** | **str**| Input on which search operation is to be performed. | 

### Return type

[**SearchUsers**](SearchUsers.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **services_for_user**
> ServicesForUser services_for_user(user_name)

Get list of services which are connected to a given user's account.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.services_for_user import ServicesForUser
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | 

    try:
        # Get list of services which are connected to a given user's account.
        api_response = api_instance.services_for_user(user_name)
        print("The response of LbCoreApi->services_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->services_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 

### Return type

[**ServicesForUser**](ServicesForUser.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**401** | Invalid authorization. |  -  |
**403** | Forbidden, you do not have permissions to view this user&#39;s information. |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **similar_users_for_user**
> SimilarUsersForUser similar_users_for_user(user_name)

Get the listen being played right now for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.similar_users_for_user import SimilarUsersForUser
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | 

    try:
        # Get the listen being played right now for user 'user_name'.
        api_response = api_instance.similar_users_for_user(user_name)
        print("The response of LbCoreApi->similar_users_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->similar_users_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 

### Return type

[**SimilarUsersForUser**](SimilarUsersForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **similarity_of_user_for_user**
> SimilarityOfUserForUser similarity_of_user_for_user(user_name, other_user_name)

Get the similarity of 'user_name' and 'other_user_name', based on their listening history.

### Example


```python
import pylbz
from pylbz.models.similarity_of_user_for_user import SimilarityOfUserForUser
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
    api_instance = pylbz.LbCoreApi(api_client)
    user_name = 'user_name_example' # str | 
    other_user_name = 'other_user_name_example' # str | 

    try:
        # Get the similarity of 'user_name' and 'other_user_name', based on their listening history.
        api_response = api_instance.similarity_of_user_for_user(user_name, other_user_name)
        print("The response of LbCoreApi->similarity_of_user_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->similarity_of_user_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **other_user_name** | **str**|  | 

### Return type

[**SimilarityOfUserForUser**](SimilarityOfUserForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**404** | The requested user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_listens**
> submit_listens(submit_listens)

Submit listens to the server.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.submit_listens import SubmitListens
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
    api_instance = pylbz.LbCoreApi(api_client)
    submit_listens = pylbz.SubmitListens() # SubmitListens | 

    try:
        # Submit listens to the server.
        api_instance.submit_listens(submit_listens)
    except Exception as e:
        print("Exception when calling LbCoreApi->submit_listens: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **submit_listens** | [**SubmitListens**](SubmitListens.md)|  | 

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

# **validate_token**
> ValidateToken validate_token()

Check whether a User Token is a valid entry in the database.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.validate_token import ValidateToken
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
    api_instance = pylbz.LbCoreApi(api_client)

    try:
        # Check whether a User Token is a valid entry in the database.
        api_response = api_instance.validate_token()
        print("The response of LbCoreApi->validate_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbCoreApi->validate_token: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ValidateToken**](ValidateToken.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The user token is valid/invalid. |  -  |
**400** | No token was sent to the endpoint. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

