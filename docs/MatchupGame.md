# MatchupGame


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **float** |  | 
**season** | **float** |  | 
**season_type** | **str** |  | 
**var_date** | **str** |  | 
**start_time_tbd** | **bool** |  | 
**neutral_site** | **bool** |  | 
**venue** | **str** |  | 
**team1_id** | **float** |  | 
**team2_id** | **float** |  | 
**team1_score** | **float** |  | 
**team2_score** | **float** |  | 
**home_team_id** | **float** |  | 
**winner_id** | **float** |  | 
**winner** | **str** |  | 
**score_conflict** | **bool** |  | 
**team1_has_profile** | **bool** |  | 
**team2_has_profile** | **bool** |  | 

## Example

```python
from cbbd.models.matchup_game import MatchupGame

# TODO update the JSON string below
json = "{}"
# create an instance of MatchupGame from a JSON string
matchup_game_instance = MatchupGame.from_json(json)
# print the JSON string representation of the object
print MatchupGame.to_json()

# convert the object into a dict
matchup_game_dict = matchup_game_instance.to_dict()
# create an instance of MatchupGame from a dict
matchup_game_from_dict = MatchupGame.from_dict(matchup_game_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


