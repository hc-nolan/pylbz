# pylbz.LbArtApi

All URIs are relative to *https://api.listenbrainz.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_cover_art_grid**](LbArtApi.md#create_cover_art_grid) | **POST** /1/art/grid/ | Create a cover art grid SVG file from the POSTed JSON data to this endpoint.
[**create_cover_art_grid_for_user**](LbArtApi.md#create_cover_art_grid_for_user) | **GET** /1/art/grid-stats/{user_name}/{time_range}/{dimension}/{layout}/{image_size} | Create a cover art grid SVG file from the stats of a given user.
[**create_custom_cover_art**](LbArtApi.md#create_custom_cover_art) | **GET** /1/art/{custom_name}/{user_name}/{time_range}/{image_size} | Create a custom cover art SVG file from the stats of a given user.
[**year_in_music**](LbArtApi.md#year_in_music) | **GET** /1/art/year-in-music/{year}/{user_name} | Create the shareable svg image using YIM stats.


# **create_cover_art_grid**
> bytearray create_cover_art_grid(create_cover_art_grid)

Create a cover art grid SVG file from the POSTed JSON data to this endpoint.

### Example


```python
import pylbz
from pylbz.models.create_cover_art_grid import CreateCoverArtGrid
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
    api_instance = pylbz.LbArtApi(api_client)
    create_cover_art_grid = pylbz.CreateCoverArtGrid() # CreateCoverArtGrid | 

    try:
        # Create a cover art grid SVG file from the POSTed JSON data to this endpoint.
        api_response = api_instance.create_cover_art_grid(create_cover_art_grid)
        print("The response of LbArtApi->create_cover_art_grid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbArtApi->create_cover_art_grid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_cover_art_grid** | [**CreateCoverArtGrid**](CreateCoverArtGrid.md)|  | 

### Return type

**bytearray**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: image/svg+xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cover art created successfully. |  -  |
**400** | Invalid JSON or invalid options in JSON passed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_cover_art_grid_for_user**
> bytearray create_cover_art_grid_for_user(user_name, time_range, dimension, layout, image_size)

Create a cover art grid SVG file from the stats of a given user.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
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
    api_instance = pylbz.LbArtApi(api_client)
    user_name = 'user_name_example' # str | The name of the user for whom to create the cover art.
    time_range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange | Must be a statistics time range.
    dimension = 56 # int | The dimension to use for this grid. A grid of dimension 3 has 3 images across and 3 images down, for a total of 9 images.
    layout = 56 # int | The layout to be used for this grid. Layout 0 is always a simple grid, but other layouts may have image images be of different sizes. See https://art.listenbrainz.org for examples of the available layouts.
    image_size = 56 # int | The size of the cover art image.

    try:
        # Create a cover art grid SVG file from the stats of a given user.
        api_response = api_instance.create_cover_art_grid_for_user(user_name, time_range, dimension, layout, image_size)
        print("The response of LbArtApi->create_cover_art_grid_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbArtApi->create_cover_art_grid_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_name** | **str**| The name of the user for whom to create the cover art. | 
 **time_range** | [**AllowedStatisticsRange**](.md)| Must be a statistics time range. | 
 **dimension** | **int**| The dimension to use for this grid. A grid of dimension 3 has 3 images across and 3 images down, for a total of 9 images. | 
 **layout** | **int**| The layout to be used for this grid. Layout 0 is always a simple grid, but other layouts may have image images be of different sizes. See https://art.listenbrainz.org for examples of the available layouts. | 
 **image_size** | **int**| The size of the cover art image. | 

### Return type

**bytearray**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/svg+xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cover art created successfully. |  -  |
**400** | Invalid JSON or invalid options in JSON passed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_custom_cover_art**
> bytearray create_custom_cover_art(custom_name, user_name, time_range, image_size)

Create a custom cover art SVG file from the stats of a given user.

### Example


```python
import pylbz
from pylbz.models.allowed_statistics_range import AllowedStatisticsRange
from pylbz.models.cover_types import CoverTypes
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
    api_instance = pylbz.LbArtApi(api_client)
    custom_name = pylbz.CoverTypes() # CoverTypes | The name of cover art to be generated.
    user_name = 'user_name_example' # str | The name of the user for whom to create the cover art.
    time_range = pylbz.AllowedStatisticsRange() # AllowedStatisticsRange | Must be a statistics time range.
    image_size = 56 # int | The size of the cover art image.

    try:
        # Create a custom cover art SVG file from the stats of a given user.
        api_response = api_instance.create_custom_cover_art(custom_name, user_name, time_range, image_size)
        print("The response of LbArtApi->create_custom_cover_art:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbArtApi->create_custom_cover_art: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **custom_name** | [**CoverTypes**](.md)| The name of cover art to be generated. | 
 **user_name** | **str**| The name of the user for whom to create the cover art. | 
 **time_range** | [**AllowedStatisticsRange**](.md)| Must be a statistics time range. | 
 **image_size** | **int**| The size of the cover art image. | 

### Return type

**bytearray**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/svg+xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cover art created successfully. |  -  |
**400** | Invalid JSON or invalid options in JSON passed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **year_in_music**
> bytearray year_in_music(year, user_name, image)

Create the shareable svg image using YIM stats.

### Example


```python
import pylbz
from pylbz.models.year_in_music_image import YearInMusicImage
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
    api_instance = pylbz.LbArtApi(api_client)
    year = 56 # int | 
    user_name = 'user_name_example' # str | The name of the user for whom to create the cover art.
    image = pylbz.YearInMusicImage() # YearInMusicImage | 

    try:
        # Create the shareable svg image using YIM stats.
        api_response = api_instance.year_in_music(year, user_name, image)
        print("The response of LbArtApi->year_in_music:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LbArtApi->year_in_music: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **int**|  | 
 **user_name** | **str**| The name of the user for whom to create the cover art. | 
 **image** | [**YearInMusicImage**](.md)|  | 

### Return type

**bytearray**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/svg+xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cover art created successfully. |  -  |
**400** | Invalid JSON or invalid options in JSON passed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

