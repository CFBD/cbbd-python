# cbbd.PlayersApi

All URIs are relative to *https://api.collegebasketballdata.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**search_players**](PlayersApi.md#search_players) | **GET** /player/search | 


# **search_players**
> List[PlayerSearchResult] search_players(search_term, season=season, team=team, position=position)



Returns roster history for up to 100 players matching the specified name.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.player_search_result import PlayerSearchResult
from cbbd.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.collegebasketballdata.com
# See configuration.py for a list of all supported configuration parameters.
configuration = cbbd.Configuration(
    host = "https://api.collegebasketballdata.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: apiKey
configuration = cbbd.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with cbbd.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = cbbd.PlayersApi(api_client)
    search_term = 'search_term_example' # str | A full or partial name containing at least three letters or digits.
    season = 56 # int | Filters results to players on a roster in the specified season. (optional)
    team = 'team_example' # str | Filters results to the specified team name. (optional)
    position = 'position_example' # str | Filters results to the specified position abbreviation. (optional)

    try:
        api_response = api_instance.search_players(search_term, season=season, team=team, position=position)
        print("The response of PlayersApi->search_players:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlayersApi->search_players: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_term** | **str**| A full or partial name containing at least three letters or digits. | 
 **season** | **int**| Filters results to players on a roster in the specified season. | [optional] 
 **team** | **str**| Filters results to the specified team name. | [optional] 
 **position** | **str**| Filters results to the specified position abbreviation. | [optional] 

### Return type

[**List[PlayerSearchResult]**](PlayerSearchResult.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

