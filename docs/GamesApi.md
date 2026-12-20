# cbbd.GamesApi

All URIs are relative to *https://api.collegebasketballdata.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_broadcasts**](GamesApi.md#get_broadcasts) | **GET** /games/media | 
[**get_game_players**](GamesApi.md#get_game_players) | **GET** /games/players | 
[**get_game_preview**](GamesApi.md#get_game_preview) | **GET** /games/{gameId}/preview | 
[**get_game_schedule**](GamesApi.md#get_game_schedule) | **GET** /games/schedule | 
[**get_game_teams**](GamesApi.md#get_game_teams) | **GET** /games/teams | 
[**get_games**](GamesApi.md#get_games) | **GET** /games | 
[**get_pregame_features**](GamesApi.md#get_pregame_features) | **GET** /games/pregame/features | 
[**get_records**](GamesApi.md#get_records) | **GET** /records | 
[**get_scoreboard**](GamesApi.md#get_scoreboard) | **GET** /scoreboard | 


# **get_broadcasts**
> List[GameMediaInfo] get_broadcasts(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, tournament=tournament)



Returns broadcast records for up to 3,000 games that match the filters, ordered by start date.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.game_media_info import GameMediaInfo
from cbbd.models.season_type import SeasonType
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
    api_instance = cbbd.GamesApi(api_client)
    start_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or after this ISO 8601 timestamp. (optional)
    end_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or before this ISO 8601 timestamp. (optional)
    team = 'team_example' # str | Filters results to the specified team name. (optional)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    season = 3.4 # float | Filters results to the specified season. (optional)
    season_type = cbbd.SeasonType() # SeasonType | Filters results to the specified season type. (optional)
    tournament = 'tournament_example' # str | Filters results to the specified tournament, such as NCAA or NIT. (optional)

    try:
        api_response = api_instance.get_broadcasts(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, tournament=tournament)
        print("The response of GamesApi->get_broadcasts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_broadcasts: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date_range** | **datetime**| Includes games starting at or after this ISO 8601 timestamp. | [optional] 
 **end_date_range** | **datetime**| Includes games starting at or before this ISO 8601 timestamp. | [optional] 
 **team** | **str**| Filters results to the specified team name. | [optional] 
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **season** | **float**| Filters results to the specified season. | [optional] 
 **season_type** | [**SeasonType**](.md)| Filters results to the specified season type. | [optional] 
 **tournament** | **str**| Filters results to the specified tournament, such as NCAA or NIT. | [optional] 

### Return type

[**List[GameMediaInfo]**](GameMediaInfo.md)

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

# **get_game_players**
> List[GameBoxScorePlayers] get_game_players(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, tournament=tournament, athlete_id=athlete_id)



Returns player box scores and advanced metrics for up to 1,000 games that match the filters, ordered by start date.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.game_box_score_players import GameBoxScorePlayers
from cbbd.models.season_type import SeasonType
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
    api_instance = cbbd.GamesApi(api_client)
    start_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or after this ISO 8601 timestamp. (optional)
    end_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or before this ISO 8601 timestamp. (optional)
    team = 'team_example' # str | Filters results to the specified team name. (optional)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    season = 3.4 # float | Filters results to the specified season. (optional)
    season_type = cbbd.SeasonType() # SeasonType | Filters results to the specified season type. (optional)
    tournament = 'tournament_example' # str | Filters results to the specified tournament, such as NCAA or NIT. (optional)
    athlete_id = 56 # int | Filters results to the specified athlete ID. (optional)

    try:
        api_response = api_instance.get_game_players(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, tournament=tournament, athlete_id=athlete_id)
        print("The response of GamesApi->get_game_players:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_game_players: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date_range** | **datetime**| Includes games starting at or after this ISO 8601 timestamp. | [optional] 
 **end_date_range** | **datetime**| Includes games starting at or before this ISO 8601 timestamp. | [optional] 
 **team** | **str**| Filters results to the specified team name. | [optional] 
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **season** | **float**| Filters results to the specified season. | [optional] 
 **season_type** | [**SeasonType**](.md)| Filters results to the specified season type. | [optional] 
 **tournament** | **str**| Filters results to the specified tournament, such as NCAA or NIT. | [optional] 
 **athlete_id** | **int**| Filters results to the specified athlete ID. | [optional] 

### Return type

[**List[GameBoxScorePlayers]**](GameBoxScorePlayers.md)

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

# **get_game_preview**
> GamePreview get_game_preview(game_id)



Returns game details and pregame analysis when available. This endpoint requires Patreon Tier 2 access or higher.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.game_preview import GamePreview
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
    api_instance = cbbd.GamesApi(api_client)
    game_id = 56 # int | The game ID.

    try:
        api_response = api_instance.get_game_preview(game_id)
        print("The response of GamesApi->get_game_preview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_game_preview: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **game_id** | **int**| The game ID. | 

### Return type

[**GamePreview**](GamePreview.md)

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

# **get_game_schedule**
> GameSchedule get_game_schedule(var_date=var_date, cursor=cursor)



Returns up to 500 games for the specified date. Defaults to today or the next day with games.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.game_schedule import GameSchedule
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
    api_instance = cbbd.GamesApi(api_client)
    var_date = 'var_date_example' # str | The Eastern date to return (YYYY-MM-DD). (optional)
    cursor = 'cursor_example' # str | The nextCursor value from the previous page. (optional)

    try:
        api_response = api_instance.get_game_schedule(var_date=var_date, cursor=cursor)
        print("The response of GamesApi->get_game_schedule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_game_schedule: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **str**| The Eastern date to return (YYYY-MM-DD). | [optional] 
 **cursor** | **str**| The nextCursor value from the previous page. | [optional] 

### Return type

[**GameSchedule**](GameSchedule.md)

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

# **get_game_teams**
> List[GameBoxScoreTeam] get_game_teams(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, tournament=tournament)



Returns team box scores and advanced metrics for up to 3,000 games that match the filters, ordered by start date.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.game_box_score_team import GameBoxScoreTeam
from cbbd.models.season_type import SeasonType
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
    api_instance = cbbd.GamesApi(api_client)
    start_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or after this ISO 8601 timestamp. (optional)
    end_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or before this ISO 8601 timestamp. (optional)
    team = 'team_example' # str | Filters results to the specified team name. (optional)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    season = 3.4 # float | Filters results to the specified season. (optional)
    season_type = cbbd.SeasonType() # SeasonType | Filters results to the specified season type. (optional)
    tournament = 'tournament_example' # str | Filters results to the specified tournament, such as NCAA or NIT. (optional)

    try:
        api_response = api_instance.get_game_teams(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, tournament=tournament)
        print("The response of GamesApi->get_game_teams:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_game_teams: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date_range** | **datetime**| Includes games starting at or after this ISO 8601 timestamp. | [optional] 
 **end_date_range** | **datetime**| Includes games starting at or before this ISO 8601 timestamp. | [optional] 
 **team** | **str**| Filters results to the specified team name. | [optional] 
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **season** | **float**| Filters results to the specified season. | [optional] 
 **season_type** | [**SeasonType**](.md)| Filters results to the specified season type. | [optional] 
 **tournament** | **str**| Filters results to the specified tournament, such as NCAA or NIT. | [optional] 

### Return type

[**List[GameBoxScoreTeam]**](GameBoxScoreTeam.md)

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

# **get_games**
> List[GameInfo] get_games(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, status=status, tournament=tournament)



Returns up to 3,000 games that match the filters, ordered by start date.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.game_info import GameInfo
from cbbd.models.game_status import GameStatus
from cbbd.models.season_type import SeasonType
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
    api_instance = cbbd.GamesApi(api_client)
    start_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or after this ISO 8601 timestamp. (optional)
    end_date_range = '2013-10-20T19:20:30+01:00' # datetime | Includes games starting at or before this ISO 8601 timestamp. (optional)
    team = 'team_example' # str | Filters results to the specified team name. (optional)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    season = 56 # int | Filters results to the specified season. (optional)
    season_type = cbbd.SeasonType() # SeasonType | Filters results to the specified season type. (optional)
    status = cbbd.GameStatus() # GameStatus | Filters results to the specified game status. (optional)
    tournament = 'tournament_example' # str | Filters results to the specified tournament, such as NCAA or NIT. (optional)

    try:
        api_response = api_instance.get_games(start_date_range=start_date_range, end_date_range=end_date_range, team=team, conference=conference, season=season, season_type=season_type, status=status, tournament=tournament)
        print("The response of GamesApi->get_games:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_games: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date_range** | **datetime**| Includes games starting at or after this ISO 8601 timestamp. | [optional] 
 **end_date_range** | **datetime**| Includes games starting at or before this ISO 8601 timestamp. | [optional] 
 **team** | **str**| Filters results to the specified team name. | [optional] 
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **season** | **int**| Filters results to the specified season. | [optional] 
 **season_type** | [**SeasonType**](.md)| Filters results to the specified season type. | [optional] 
 **status** | [**GameStatus**](.md)| Filters results to the specified game status. | [optional] 
 **tournament** | **str**| Filters results to the specified tournament, such as NCAA or NIT. | [optional] 

### Return type

[**List[GameInfo]**](GameInfo.md)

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

# **get_pregame_features**
> PregameFeatures get_pregame_features(season, game_id=game_id, team_id=team_id, var_date=var_date, cursor=cursor)



Returns up to 500 rows of pregame features, one per team per game.
This endpoint requires Patreon Tier 2 access or higher. Earlier seasons require Tier 3 access or higher.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.pregame_features import PregameFeatures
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
    api_instance = cbbd.GamesApi(api_client)
    season = 56 # int | The season to return.
    game_id = 56 # int | Filters results to the specified game ID. (optional)
    team_id = 56 # int | Filters results to the specified team ID. (optional)
    var_date = 'var_date_example' # str | Filters results to the specified Eastern date (YYYY-MM-DD). (optional)
    cursor = 'cursor_example' # str | The nextCursor value from the previous page. (optional)

    try:
        api_response = api_instance.get_pregame_features(season, game_id=game_id, team_id=team_id, var_date=var_date, cursor=cursor)
        print("The response of GamesApi->get_pregame_features:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_pregame_features: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | **int**| The season to return. | 
 **game_id** | **int**| Filters results to the specified game ID. | [optional] 
 **team_id** | **int**| Filters results to the specified team ID. | [optional] 
 **var_date** | **str**| Filters results to the specified Eastern date (YYYY-MM-DD). | [optional] 
 **cursor** | **str**| The nextCursor value from the previous page. | [optional] 

### Return type

[**PregameFeatures**](PregameFeatures.md)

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

# **get_records**
> List[TeamRecords] get_records(season=season, team=team, conference=conference, team_id=team_id)



Returns team records and splits. Provide at least a season or team.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.team_records import TeamRecords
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
    api_instance = cbbd.GamesApi(api_client)
    season = 56 # int | Filters results to the specified season. Omit to return only seasons the team played. (optional)
    team = 'team_example' # str | Filters results to the specified team name. Omit when using teamId. (optional)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)
    team_id = 56 # int | Filters results to the specified team ID. (optional)

    try:
        api_response = api_instance.get_records(season=season, team=team, conference=conference, team_id=team_id)
        print("The response of GamesApi->get_records:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_records: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | **int**| Filters results to the specified season. Omit to return only seasons the team played. | [optional] 
 **team** | **str**| Filters results to the specified team name. Omit when using teamId. | [optional] 
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 
 **team_id** | **int**| Filters results to the specified team ID. | [optional] 

### Return type

[**List[TeamRecords]**](TeamRecords.md)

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

# **get_scoreboard**
> List[ScoreboardGame] get_scoreboard(conference=conference)



Returns live scoreboard data. This endpoint requires Patreon Tier 1 access or higher.

### Example

* Bearer Authentication (apiKey):
```python
import time
import os
import cbbd
from cbbd.models.scoreboard_game import ScoreboardGame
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
    api_instance = cbbd.GamesApi(api_client)
    conference = 'conference_example' # str | Filters results to the specified conference abbreviation. (optional)

    try:
        api_response = api_instance.get_scoreboard(conference=conference)
        print("The response of GamesApi->get_scoreboard:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->get_scoreboard: %s\n" % e)
```



### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conference** | **str**| Filters results to the specified conference abbreviation. | [optional] 

### Return type

[**List[ScoreboardGame]**](ScoreboardGame.md)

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

