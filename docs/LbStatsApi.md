# pylbz.LbStatsApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**artist_map_for_user**](LbStatsApi.md#artist_map_for_user) | **GET** /1/stats/user/{user_name}/artist-map | Get the artist map for user &#39;user_name&#39;.
[**daily_activity_for_user**](LbStatsApi.md#daily_activity_for_user) | **GET** /1/stats/user/{user_name}/daily-activity | Get the daily activity for user &#39;user_name&#39;.
[**listeners_for_artist**](LbStatsApi.md#listeners_for_artist) | **GET** /1/stats/artist/{artist_mbid}/listeners | Get top listeners for artist &#39;artist_mbid&#39;.
[**listeners_for_release_group**](LbStatsApi.md#listeners_for_release_group) | **GET** /1/stats/release-group/{release_group_mbid}/listeners | Get top listeners for release group &#39;release_group_mbid&#39;.
[**listening_activity_for_user**](LbStatsApi.md#listening_activity_for_user) | **GET** /1/stats/user/{user_name}/listening-activity | Get the listening activity for user &#39;user_name&#39;.
[**sitewide_artist_map**](LbStatsApi.md#sitewide_artist_map) | **GET** /1/stats/sitewide/artist-map | Get sitewide top recordings.
[**sitewide_listening_activity**](LbStatsApi.md#sitewide_listening_activity) | **GET** /1/stats/sitewide/listening-activity | Get sitewide top recordings.
[**sitewide_top_artists**](LbStatsApi.md#sitewide_top_artists) | **GET** /1/stats/sitewide/artists | Get sitewide top artists.
[**sitewide_top_recordings**](LbStatsApi.md#sitewide_top_recordings) | **GET** /1/stats/sitewide/recordings | Get sitewide top recordings.
[**sitewide_top_release_groups**](LbStatsApi.md#sitewide_top_release_groups) | **GET** /1/stats/sitewide/release-groups | Get sitewide top release groups.
[**sitewide_top_releases**](LbStatsApi.md#sitewide_top_releases) | **GET** /1/stats/sitewide/releases | Get sitewide top releases.
[**top_artists_for_user**](LbStatsApi.md#top_artists_for_user) | **GET** /1/stats/user/{user_name}/artists | Get top artists for user &#39;user_name&#39;.
[**top_recordings_for_user**](LbStatsApi.md#top_recordings_for_user) | **GET** /1/stats/user/{user_name}/recordings | Get top recordings for user &#39;user_name&#39;.
[**top_release_groups_for_user**](LbStatsApi.md#top_release_groups_for_user) | **GET** /1/stats/user/{user_name}/release-groups | Get top release groups for user &#39;user_name&#39;.
[**top_releases_for_user**](LbStatsApi.md#top_releases_for_user) | **GET** /1/stats/user/{user_name}/releases | Get top releases for user &#39;user_name&#39;.
[**year_in_music_for_user**](LbStatsApi.md#year_in_music_for_user) | **GET** /1/stats/user/{user_name}/year-in-music/{year} | Get sitewide top recordings.


# **artist_map_for_user**
> ArtistMapForUser artist_map_for_user(user_name, range=range, force_recalculate=force_recalculate)

Get the artist map for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.artist_map_for_user import ArtistMapForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)
    force_recalculate = False # bool | Optional, recalculate the data instead of returning the cached result. (optional) (default to False)

    try:
        # Get the artist map for user 'user_name'.
        api_response = api_instance.artist_map_for_user(user_name, range=range, force_recalculate=force_recalculate)
        print("The response of LbStatsApi->artist_map_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->artist_map_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 
 **force_recalculate** | **bool**| Optional, recalculate the data instead of returning the cached result. | [optional] [default to False]

### Return type

[**ArtistMapForUser**](ArtistMapForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **daily_activity_for_user**
> DailyActivityForUser daily_activity_for_user(user_name, range=range)

Get the daily activity for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.daily_activity_for_user import DailyActivityForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get the daily activity for user 'user_name'.
        api_response = api_instance.daily_activity_for_user(user_name, range=range)
        print("The response of LbStatsApi->daily_activity_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->daily_activity_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**DailyActivityForUser**](DailyActivityForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listeners_for_artist**
> ListenersForArtist listeners_for_artist(artist_mbid, range=range)

Get top listeners for artist 'artist_mbid'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.listeners_for_artist import ListenersForArtist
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
    api_instance = pylbz.LbStatsApi(api_client)
    artist_mbid = 'artist_mbid_example' # str | 
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get top listeners for artist 'artist_mbid'.
        api_response = api_instance.listeners_for_artist(artist_mbid, range=range)
        print("The response of LbStatsApi->listeners_for_artist:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->listeners_for_artist: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artist_mbid** | **str**|  | 
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**ListenersForArtist**](ListenersForArtist.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the artist haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | Entity not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listeners_for_release_group**
> ListenersForReleaseGroup listeners_for_release_group(release_group_mbid, range=range)

Get top listeners for release group 'release_group_mbid'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.listeners_for_release_group import ListenersForReleaseGroup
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
    api_instance = pylbz.LbStatsApi(api_client)
    release_group_mbid = 'release_group_mbid_example' # str | 
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get top listeners for release group 'release_group_mbid'.
        api_response = api_instance.listeners_for_release_group(release_group_mbid, range=range)
        print("The response of LbStatsApi->listeners_for_release_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->listeners_for_release_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_group_mbid** | **str**|  | 
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**ListenersForReleaseGroup**](ListenersForReleaseGroup.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the artist haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | Entity not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listening_activity_for_user**
> ListeningActivityForUser listening_activity_for_user(user_name, range=range)

Get the listening activity for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.listening_activity_for_user import ListeningActivityForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get the listening activity for user 'user_name'.
        api_response = api_instance.listening_activity_for_user(user_name, range=range)
        print("The response of LbStatsApi->listening_activity_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->listening_activity_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**ListeningActivityForUser**](ListeningActivityForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sitewide_artist_map**
> SitewideArtistMap sitewide_artist_map(range=range, force_recalculate=force_recalculate)

Get sitewide top recordings.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.sitewide_artist_map import SitewideArtistMap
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
    api_instance = pylbz.LbStatsApi(api_client)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)
    force_recalculate = False # bool | Optional, recalculate the data instead of returning the cached result. (optional) (default to False)

    try:
        # Get sitewide top recordings.
        api_response = api_instance.sitewide_artist_map(range=range, force_recalculate=force_recalculate)
        print("The response of LbStatsApi->sitewide_artist_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->sitewide_artist_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 
 **force_recalculate** | **bool**| Optional, recalculate the data instead of returning the cached result. | [optional] [default to False]

### Return type

[**SitewideArtistMap**](SitewideArtistMap.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sitewide_listening_activity**
> SitewideListeningActivity sitewide_listening_activity(range=range)

Get sitewide top recordings.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.sitewide_listening_activity import SitewideListeningActivity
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
    api_instance = pylbz.LbStatsApi(api_client)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get sitewide top recordings.
        api_response = api_instance.sitewide_listening_activity(range=range)
        print("The response of LbStatsApi->sitewide_listening_activity:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->sitewide_listening_activity: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**SitewideListeningActivity**](SitewideListeningActivity.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sitewide_top_artists**
> SitewideTopArtists sitewide_top_artists(count=count, offset=offset, range=range)

Get sitewide top artists.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.sitewide_top_artists import SitewideTopArtists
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
    api_instance = pylbz.LbStatsApi(api_client)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get sitewide top artists.
        api_response = api_instance.sitewide_top_artists(count=count, offset=offset, range=range)
        print("The response of LbStatsApi->sitewide_top_artists:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->sitewide_top_artists: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**SitewideTopArtists**](SitewideTopArtists.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the artist haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | Entity not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sitewide_top_recordings**
> SitewideTopRecordings sitewide_top_recordings(count=count, offset=offset, range=range)

Get sitewide top recordings.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.sitewide_top_recordings import SitewideTopRecordings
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
    api_instance = pylbz.LbStatsApi(api_client)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get sitewide top recordings.
        api_response = api_instance.sitewide_top_recordings(count=count, offset=offset, range=range)
        print("The response of LbStatsApi->sitewide_top_recordings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->sitewide_top_recordings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**SitewideTopRecordings**](SitewideTopRecordings.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sitewide_top_release_groups**
> SitewideTopReleaseGroups sitewide_top_release_groups(count=count, offset=offset, range=range)

Get sitewide top release groups.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.sitewide_top_release_groups import SitewideTopReleaseGroups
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
    api_instance = pylbz.LbStatsApi(api_client)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get sitewide top release groups.
        api_response = api_instance.sitewide_top_release_groups(count=count, offset=offset, range=range)
        print("The response of LbStatsApi->sitewide_top_release_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->sitewide_top_release_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**SitewideTopReleaseGroups**](SitewideTopReleaseGroups.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sitewide_top_releases**
> SitewideTopReleases sitewide_top_releases(count=count, offset=offset, range=range)

Get sitewide top releases.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.sitewide_top_releases import SitewideTopReleases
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
    api_instance = pylbz.LbStatsApi(api_client)
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get sitewide top releases.
        api_response = api_instance.sitewide_top_releases(count=count, offset=offset, range=range)
        print("The response of LbStatsApi->sitewide_top_releases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->sitewide_top_releases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**SitewideTopReleases**](SitewideTopReleases.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the artist haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | Entity not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **top_artists_for_user**
> TopArtistsForUser top_artists_for_user(user_name, count=count, offset=offset, range=range)

Get top artists for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.top_artists_for_user import TopArtistsForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get top artists for user 'user_name'.
        api_response = api_instance.top_artists_for_user(user_name, count=count, offset=offset, range=range)
        print("The response of LbStatsApi->top_artists_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->top_artists_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**TopArtistsForUser**](TopArtistsForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **top_recordings_for_user**
> TopRecordingsForUser top_recordings_for_user(user_name, count=count, offset=offset, range=range)

Get top recordings for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.top_recordings_for_user import TopRecordingsForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get top recordings for user 'user_name'.
        api_response = api_instance.top_recordings_for_user(user_name, count=count, offset=offset, range=range)
        print("The response of LbStatsApi->top_recordings_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->top_recordings_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**TopRecordingsForUser**](TopRecordingsForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **top_release_groups_for_user**
> TopReleaseGroupsForUser top_release_groups_for_user(user_name, count=count, offset=offset, range=range)

Get top release groups for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.top_release_groups_for_user import TopReleaseGroupsForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get top release groups for user 'user_name'.
        api_response = api_instance.top_release_groups_for_user(user_name, count=count, offset=offset, range=range)
        print("The response of LbStatsApi->top_release_groups_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->top_release_groups_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**TopReleaseGroupsForUser**](TopReleaseGroupsForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **top_releases_for_user**
> TopReleasesForUser top_releases_for_user(user_name, count=count, offset=offset, range=range)

Get top releases for user 'user_name'.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.top_releases_for_user import TopReleasesForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    count = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)
    range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange |  (optional)

    try:
        # Get top releases for user 'user_name'.
        api_response = api_instance.top_releases_for_user(user_name, count=count, offset=offset, range=range)
        print("The response of LbStatsApi->top_releases_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->top_releases_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **count** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]
 **range** | [**AllowedStatisticsRange**](.md)|  | [optional] 

### Return type

[**TopReleasesForUser**](TopReleasesForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful query, you have data! |  -  |
**204** | Statistics for the user haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |
**404** | User not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **year_in_music_for_user**
> YearInMusicForUser year_in_music_for_user(user_name, year)

Get sitewide top recordings.

### Example


```python
import pylbz
from pylbz.models.year_in_music_for_user import YearInMusicForUser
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
    api_instance = pylbz.LbStatsApi(api_client)
    user_name = 'user_name_example' # str | 
    year = 56 # int | 

    try:
        # Get sitewide top recordings.
        api_response = api_instance.year_in_music_for_user(user_name, year)
        print("The response of LbStatsApi->year_in_music_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbStatsApi->year_in_music_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**|  | 
 **year** | **int**|  | 

### Return type

[**YearInMusicForUser**](YearInMusicForUser.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful query, you have data! |  -  |
**204** | Statistics haven&#39;t been calculated, empty response will be returned. |  -  |
**400** | Bad request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

