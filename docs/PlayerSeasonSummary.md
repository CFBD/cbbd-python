# PlayerSeasonSummary

Percentages are rounded to one decimal place. Undefined rates are null.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **int** |  | 
**season_label** | **str** |  | 
**team_id** | **int** |  | 
**team** | **str** |  | 
**conference** | **str** |  | 
**athlete_id** | **int** |  | 
**athlete_source_id** | **str** |  | 
**name** | **str** |  | 
**position** | **str** | Blank when the position is unavailable. | 
**games** | **float** |  | 
**starts** | **float** |  | 
**minutes** | **float** |  | 
**points** | **float** |  | 
**turnovers** | **float** |  | 
**fouls** | **float** |  | 
**assists** | **float** |  | 
**steals** | **float** |  | 
**blocks** | **float** |  | 
**usage** | **float** |  | 
**offensive_rating** | **float** |  | 
**defensive_rating** | **float** |  | 
**net_rating** | **float** |  | 
**porpag** | **float** |  | 
**effective_field_goal_pct** | **float** |  | 
**true_shooting_pct** | **float** | Points divided by 2 × (FGA + 0.44 × FTA). A fraction in season stats and a percentage in summaries. | 
**assists_turnover_ratio** | **float** |  | 
**free_throw_rate** | **float** | Box score free throw attempts per 100 field goal attempts. | 
**offensive_rebound_pct** | **float** |  | 
**field_goals** | [**TeamSeasonUnitStatsFieldGoals**](TeamSeasonUnitStatsFieldGoals.md) |  | 
**two_point_field_goals** | [**TeamSeasonUnitStatsFieldGoals**](TeamSeasonUnitStatsFieldGoals.md) |  | 
**three_point_field_goals** | [**TeamSeasonUnitStatsFieldGoals**](TeamSeasonUnitStatsFieldGoals.md) |  | 
**free_throws** | [**TeamSeasonUnitStatsFieldGoals**](TeamSeasonUnitStatsFieldGoals.md) |  | 
**rebounds** | [**TeamBoxScoreRebounds**](TeamBoxScoreRebounds.md) |  | 
**win_shares** | [**PlayerSeasonSummaryWinShares**](PlayerSeasonSummaryWinShares.md) |  | 
**shooting** | [**PlayerSeasonShotProfile**](PlayerSeasonShotProfile.md) | Null if no field goal or free throw attempts were attributed to the player. | 

## Example

```python
from cbbd.models.player_season_summary import PlayerSeasonSummary

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonSummary from a JSON string
player_season_summary_instance = PlayerSeasonSummary.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonSummary.to_json()

# convert the object into a dict
player_season_summary_dict = player_season_summary_instance.to_dict()
# create an instance of PlayerSeasonSummary from a dict
player_season_summary_from_dict = PlayerSeasonSummary.from_dict(player_season_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


