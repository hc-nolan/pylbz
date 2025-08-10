# pylbz.LbPlaylistsApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**append_recordings**](LbPlaylistsApi.md#append_recordings) | **POST** /1/playlist/{playlist_mbid}/item/add/{offset} | Append recordings to an existing playlist by posting a playlist with one of more recordings in it. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf .  If the offset is provided in the URL, then the recordings will be added at that offset, otherwise they will be added at the end of the playlist.
[**copy_playlist**](LbPlaylistsApi.md#copy_playlist) | **POST** /1/playlist/{playlist_mbid}/copy | Copy a playlist - the new playlist will be given the name “Copy of &lt;playlist_name&gt;”. POST body data does not need to contain anything.
[**create_playlist**](LbPlaylistsApi.md#create_playlist) | **POST** /1/playlist/create | Create a playlist
[**delete_playlist**](LbPlaylistsApi.md#delete_playlist) | **POST** /1/playlist/{playlist_mbid}/delete | Delete a playlist.
[**edit_playlist**](LbPlaylistsApi.md#edit_playlist) | **POST** /1/playlist/edit/{playlist_mbid} | Create a playlist. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf . To create an empty playlist, you can send an empty playlist with only the title field filled out. If you would like to create a playlist populated with recordings, each of the track items in the playlist must have an identifier element that contains the MusicBrainz recording that includes the recording MBID.  When creating a playlist, only the playlist title and the track identifier elements will be used - all other elements in the posted JSPF wil be ignored.  If a created_for field is found and the user is not an approved playlist bot, then a 403 forbidden will be raised.
[**fetch_playlist**](LbPlaylistsApi.md#fetch_playlist) | **GET** /1/playlist/{playlist_mbid} | Fetch the given playlist.
[**item_delete**](LbPlaylistsApi.md#item_delete) | **POST** /1/playlist/{playlist_mbid}/item/delete | Delete an item in a playlist.
[**move_item**](LbPlaylistsApi.md#move_item) | **POST** /1/playlist/{playlist_mbid}/item/move | To move an item in a playlist, the POST data needs to specify the recording MBID and current index of the track to move (from), where to move it to (to) and how many tracks from that position should be moved (count).
[**playlists_created_for_user**](LbPlaylistsApi.md#playlists_created_for_user) | **GET** /1/user/{playlist_user_name}/playlists/createdfor | Fetch playlist metadata in JSPF format without recordings that have been created for the user.
[**playlists_for_user**](LbPlaylistsApi.md#playlists_for_user) | **GET** /1/user/{playlist_user_name}/playlists | Fetch playlist metadata in JSPF format without recordings for the given user.
[**playlists_for_user_collaborator**](LbPlaylistsApi.md#playlists_for_user_collaborator) | **GET** /1/user/{playlist_user_name}/playlists/collaborator | Fetch playlist metadata in JSPF format without recordings for which a user is a collaborator. If a playlist is private, it will only be returned if the caller is authorized to edit that playlist.
[**search_playlists**](LbPlaylistsApi.md#search_playlists) | **GET** /1/playlist/search | Search for playlists by name or description. The search query must be at least 3 characters long.


# **append_recordings**
> append_recordings(playlist_mbid, offset, playlist)

Append recordings to an existing playlist by posting a playlist with one of more recordings in it. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf .  If the offset is provided in the URL, then the recordings will be added at that offset, otherwise they will be added at the end of the playlist.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.playlist import Playlist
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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to append to.
    offset = 56 # int | Offset.
    playlist = pylbz.Playlist() # Playlist | 

    try:
        # Append recordings to an existing playlist by posting a playlist with one of more recordings in it. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf .  If the offset is provided in the URL, then the recordings will be added at that offset, otherwise they will be added at the end of the playlist.
        api_instance.append_recordings(playlist_mbid, offset, playlist)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->append_recordings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to append to. | 
 **offset** | **int**| Offset. | 
 **playlist** | [**Playlist**](Playlist.md)|  | 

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
**200** | Playlist accepted. |  -  |
**400** | Invalid JSON sent, see error message for details. |  -  |
**401** | Invalid authorization. See error message for details. |  -  |
**403** | Forbidden. The requesting user was not allowed to carry out this operation. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **copy_playlist**
> copy_playlist(playlist_mbid)

Copy a playlist - the new playlist will be given the name “Copy of <playlist_name>”. POST body data does not need to contain anything.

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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to append to.

    try:
        # Copy a playlist - the new playlist will be given the name “Copy of <playlist_name>”. POST body data does not need to contain anything.
        api_instance.copy_playlist(playlist_mbid)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->copy_playlist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to append to. | 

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
**200** | Playlist copied. |  -  |
**401** | Invalid authorization. See error message for details. |  -  |
**403** | Forbidden. The requesting user was not allowed to carry out this operation. |  -  |
**404** | Playlist not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_playlist**
> CreatePlaylist200Response create_playlist(create_playlist_request)

Create a playlist

Create a playlist. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf . To create an empty playlist, you can send an empty playlist with only the title field filled out. If you would like to create a playlist populated with recordings, each of the track items in the playlist must have an identifier element that contains the MusicBrainz recording that includes the recording MBID.

When creating a playlist, only the playlist title and the track identifier elements will be used - all other elements in the posted JSPF wil be ignored.

If a created_for field is found and the user is not an approved playlist bot, then a 403 forbidden will be raised.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.create_playlist200_response import CreatePlaylist200Response
from pylbz.models.create_playlist_request import CreatePlaylistRequest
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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    create_playlist_request = pylbz.CreatePlaylistRequest() # CreatePlaylistRequest | 

    try:
        # Create a playlist
        api_response = api_instance.create_playlist(create_playlist_request)
        print("The response of LbPlaylistsApi->create_playlist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->create_playlist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_playlist_request** | [**CreatePlaylistRequest**](CreatePlaylistRequest.md)|  | 

### Return type

[**CreatePlaylist200Response**](CreatePlaylist200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Playlist accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |
**403** | The submitting user is not allowed to create playlists for other users. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_playlist**
> delete_playlist(playlist_mbid)

Delete a playlist.

POST body data does not need to contain anything.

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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to fetch.

    try:
        # Delete a playlist.
        api_instance.delete_playlist(playlist_mbid)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->delete_playlist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to fetch. | 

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
**200** | Playlist deleted. |  -  |
**401** | Invalid authorization. |  -  |
**403** | The requesting user was not allowed to carry out this operation. |  -  |
**404** | Playlist not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_playlist**
> edit_playlist(playlist_mbid, create_playlist_request)

Create a playlist. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf . To create an empty playlist, you can send an empty playlist with only the title field filled out. If you would like to create a playlist populated with recordings, each of the track items in the playlist must have an identifier element that contains the MusicBrainz recording that includes the recording MBID.  When creating a playlist, only the playlist title and the track identifier elements will be used - all other elements in the posted JSPF wil be ignored.  If a created_for field is found and the user is not an approved playlist bot, then a 403 forbidden will be raised.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.create_playlist_request import CreatePlaylistRequest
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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to edit.
    create_playlist_request = pylbz.CreatePlaylistRequest() # CreatePlaylistRequest | 

    try:
        # Create a playlist. The playlist must be in JSPF format with MusicBrainz extensions, which is defined here: https://musicbrainz.org/doc/jspf . To create an empty playlist, you can send an empty playlist with only the title field filled out. If you would like to create a playlist populated with recordings, each of the track items in the playlist must have an identifier element that contains the MusicBrainz recording that includes the recording MBID.  When creating a playlist, only the playlist title and the track identifier elements will be used - all other elements in the posted JSPF wil be ignored.  If a created_for field is found and the user is not an approved playlist bot, then a 403 forbidden will be raised.
        api_instance.edit_playlist(playlist_mbid, create_playlist_request)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->edit_playlist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to edit. | 
 **create_playlist_request** | [**CreatePlaylistRequest**](CreatePlaylistRequest.md)|  | 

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
**200** | Playlist accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |
**403** | The submitting user is not allowed to create playlists for other users. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch_playlist**
> CreatePlaylistRequest fetch_playlist(playlist_mbid, fetch_metadata=fetch_metadata)

Fetch the given playlist.

### Example


```python
import pylbz
from pylbz.models.create_playlist_request import CreatePlaylistRequest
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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to fetch.
    fetch_metadata = True # bool | Optional, pass value ‘false' to skip lookup up recording metadata. (optional)

    try:
        # Fetch the given playlist.
        api_response = api_instance.fetch_playlist(playlist_mbid, fetch_metadata=fetch_metadata)
        print("The response of LbPlaylistsApi->fetch_playlist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->fetch_playlist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to fetch. | 
 **fetch_metadata** | **bool**| Optional, pass value ‘false&#39; to skip lookup up recording metadata. | [optional] 

### Return type

[**CreatePlaylistRequest**](CreatePlaylistRequest.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Yay, you have data! |  -  |
**401** | Invalid authorization. See error message for details. |  -  |
**404** | Playlist not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **item_delete**
> item_delete(playlist_mbid, item_delete_request)

Delete an item in a playlist.

To delete an item in a playlist, the POST data needs to specify the recording MBID and current index of the track to delete, and how many tracks from that position should be moved deleted.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.item_delete_request import ItemDeleteRequest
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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to fetch.
    item_delete_request = pylbz.ItemDeleteRequest() # ItemDeleteRequest | 

    try:
        # Delete an item in a playlist.
        api_instance.item_delete(playlist_mbid, item_delete_request)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->item_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to fetch. | 
 **item_delete_request** | [**ItemDeleteRequest**](ItemDeleteRequest.md)|  | 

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
**200** | Playlist accepted. |  -  |
**400** | Invalid JSON sent. |  -  |
**401** | Invalid authorization. |  -  |
**403** | The requesting user was not allowed to carry out this operation. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **move_item**
> move_item(playlist_mbid, move_item_request)

To move an item in a playlist, the POST data needs to specify the recording MBID and current index of the track to move (from), where to move it to (to) and how many tracks from that position should be moved (count).

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import pylbz
from pylbz.models.move_item_request import MoveItemRequest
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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_mbid = 'playlist_mbid_example' # str | The playlist mbid to append to.
    move_item_request = pylbz.MoveItemRequest() # MoveItemRequest | 

    try:
        # To move an item in a playlist, the POST data needs to specify the recording MBID and current index of the track to move (from), where to move it to (to) and how many tracks from that position should be moved (count).
        api_instance.move_item(playlist_mbid, move_item_request)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->move_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_mbid** | **str**| The playlist mbid to append to. | 
 **move_item_request** | [**MoveItemRequest**](MoveItemRequest.md)|  | 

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
**200** | Move operation succeeded. |  -  |
**400** | Invalid JSON sent, see error message for details. |  -  |
**401** | Invalid authorization. See error message for details. |  -  |
**403** | Forbidden. The requesting user was not allowed to carry out this operation. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **playlists_created_for_user**
> Playlists playlists_created_for_user(playlist_user_name, count=count, offset=offset)

Fetch playlist metadata in JSPF format without recordings that have been created for the user.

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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_user_name = 'playlist_user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 56 # int |  (optional)

    try:
        # Fetch playlist metadata in JSPF format without recordings that have been created for the user.
        api_response = api_instance.playlists_created_for_user(playlist_user_name, count=count, offset=offset)
        print("The response of LbPlaylistsApi->playlists_created_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->playlists_created_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] 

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

# **playlists_for_user**
> Playlists playlists_for_user(playlist_user_name, count=count, offset=offset)

Fetch playlist metadata in JSPF format without recordings for the given user.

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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_user_name = 'playlist_user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 56 # int |  (optional)

    try:
        # Fetch playlist metadata in JSPF format without recordings for the given user.
        api_response = api_instance.playlists_for_user(playlist_user_name, count=count, offset=offset)
        print("The response of LbPlaylistsApi->playlists_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->playlists_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] 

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

# **playlists_for_user_collaborator**
> Playlists playlists_for_user_collaborator(playlist_user_name, count=count, offset=offset)

Fetch playlist metadata in JSPF format without recordings for which a user is a collaborator. If a playlist is private, it will only be returned if the caller is authorized to edit that playlist.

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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    playlist_user_name = 'playlist_user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 56 # int |  (optional)

    try:
        # Fetch playlist metadata in JSPF format without recordings for which a user is a collaborator. If a playlist is private, it will only be returned if the caller is authorized to edit that playlist.
        api_response = api_instance.playlists_for_user_collaborator(playlist_user_name, count=count, offset=offset)
        print("The response of LbPlaylistsApi->playlists_for_user_collaborator:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->playlists_for_user_collaborator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **playlist_user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] 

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
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_playlists**
> Playlists search_playlists(query)

Search for playlists by name or description. The search query must be at least 3 characters long.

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
    api_instance = pylbz.LbPlaylistsApi(api_client)
    query = 'query_example' # str | 

    try:
        # Search for playlists by name or description. The search query must be at least 3 characters long.
        api_response = api_instance.search_playlists(query)
        print("The response of LbPlaylistsApi->search_playlists:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbPlaylistsApi->search_playlists: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **str**|  | 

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
**400** | Invalid query string, see error message for details. |  -  |
**401** | Invalid authorization. See error message for details. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

