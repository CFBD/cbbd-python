# cbbd.TeamsApi

All URIs are relative to *https://api.collegebasketballdata.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_directory**](TeamsApi.md#get_directory) | **GET** /teams/directory | 
[**get_matchup**](TeamsApi.md#get_matchup) | **GET** /teams/matchup | 
[**get_overview**](TeamsApi.md#get_overview) | **GET** /teams/{teamId}/season/{season}/overview | 
[**get_team_roster**](TeamsApi.md#get_team_roster) | **GET** /teams/roster | 
[**get_teams**](TeamsApi.md#get_teams) | **GET** /teams | 
[**get_teams_ats**](TeamsApi.md#get_teams_ats) | **GET** /teams/ats | 


# **get_directory**
> TeamDirectory get_directory(season)



Returns full team directory and metadata for the specified season.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.team_directory import TeamDirectory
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
    api_instance = cbbd.TeamsApi(api_client)
    season = 56 # int | 

    try:
        api_response = api_instance.get_directory(season)
        print("The response of TeamsApi->get_directory:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TeamsApi->get_directory: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | **int**|  | 

### Return type

[**TeamDirectory**](TeamDirectory.md)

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

# **get_matchup**
> Matchup get_matchup(team1=team1, team2=team2, min_season=min_season, max_season=max_season, team1_id=team1_id, team2_id=team2_id)



Returns historical matchups between two teams.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.matchup import Matchup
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
    api_instance = cbbd.TeamsApi(api_client)
    team1 = 'team1_example' # str | The first team name. Provide either team1 or team1Id. (optional)
    team2 = 'team2_example' # str | The second team name. Provide either team2 or team2Id. (optional)
    min_season = 56 # int | Includes games in or after this season. (optional)
    max_season = 56 # int | Includes games in or before this season. (optional)
    team1_id = 56 # int | The first team's ID. (optional)
    team2_id = 56 # int | The second team's ID. (optional)

    try:
        api_response = api_instance.get_matchup(team1=team1, team2=team2, min_season=min_season, max_season=max_season, team1_id=team1_id, team2_id=team2_id)
        print("The response of TeamsApi->get_matchup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TeamsApi->get_matchup: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team1** | **str**| The first team name. Provide either team1 or team1Id. | [optional] 
 **team2** | **str**| The second team name. Provide either team2 or team2Id. | [optional] 
 **min_season** | **int**| Includes games in or after this season. | [optional] 
 **max_season** | **int**| Includes games in or before this season. | [optional] 
 **team1_id** | **int**| The first team&#39;s ID. | [optional] 
 **team2_id** | **int**| The second team&#39;s ID. | [optional] 

### Return type

[**Matchup**](Matchup.md)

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

# **get_overview**
> TeamSeasonOverview get_overview(team_id, season)



Returns a stored full-season team overview

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.team_season_overview import TeamSeasonOverview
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
    api_instance = cbbd.TeamsApi(api_client)
    team_id = 56 # int | Team ID filter
    season = 56 # int | Season filter

    try:
        api_response = api_instance.get_overview(team_id, season)
        print("The response of TeamsApi->get_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TeamsApi->get_overview: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_id** | **int**| Team ID filter | 
 **season** | **int**| Season filter | 

### Return type

[**TeamSeasonOverview**](TeamSeasonOverview.md)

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

# **get_team_roster**
> List[TeamRoster] get_team_roster(season, team=team)



Returns team rosters for a season.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.team_roster import TeamRoster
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
    api_instance = cbbd.TeamsApi(api_client)
    season = 56 # int | The season to return.
    team = 'team_example' # str | Filters results to the specified team name. (optional)

    try:
        api_response = api_instance.get_team_roster(season, team=team)
        print("The response of TeamsApi->get_team_roster:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TeamsApi->get_team_roster: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | **int**| The season to return. | 
 **team** | **str**| Filters results to the specified team name. | [optional] 

### Return type

[**List[TeamRoster]**](TeamRoster.md)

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

# **get_teams**
> List[TeamInfo] get_teams(conference=conference, season=season)



Returns team and conference information.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.team_info import TeamInfo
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
    api_instance = cbbd.TeamsApi(api_client)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    season = 56 # int | Returns conference membership for the specified season. (optional)

    try:
        api_response = api_instance.get_teams(conference=conference, season=season)
        print("The response of TeamsApi->get_teams:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TeamsApi->get_teams: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **season** | **int**| Returns conference membership for the specified season. | [optional] 

### Return type

[**List[TeamInfo]**](TeamInfo.md)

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

# **get_teams_ats**
> List[TeamATS] get_teams_ats(season, team=team, conference=conference, team_id=team_id)



Returns against-the-spread records for a season.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.team_ats import TeamATS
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
    api_instance = cbbd.TeamsApi(api_client)
    season = 56 # int | The season to return.
    team = 'team_example' # str | Filters results to the specified team name. Omit when using teamId. (optional)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    team_id = 56 # int | Filters results to the specified team ID. (optional)

    try:
        api_response = api_instance.get_teams_ats(season, team=team, conference=conference, team_id=team_id)
        print("The response of TeamsApi->get_teams_ats:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TeamsApi->get_teams_ats: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | **int**| The season to return. | 
 **team** | **str**| Filters results to the specified team name. Omit when using teamId. | [optional] 
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **team_id** | **int**| Filters results to the specified team ID. | [optional] 

### Return type

[**List[TeamATS]**](TeamATS.md)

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

