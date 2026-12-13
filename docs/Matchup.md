# Matchup


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**team1** | **str** |  | 
**team2** | **str** |  | 
**team1_id** | **float** |  | 
**team2_id** | **float** |  | 
**min_season** | **float** |  | 
**max_season** | **float** |  | 
**team1_wins** | **float** |  | 
**team2_wins** | **float** |  | 
**unresolved** | **float** |  | 
**unknown_eligibility_games** | **float** |  | 
**score_conflict_games** | **float** |  | 
**games** | [**List[MatchupGame]**](MatchupGame.md) |  | 

## Example

```python
from cbbd.models.matchup import Matchup

# TODO update the JSON string below
json = "{}"
# create an instance of Matchup from a JSON string
matchup_instance = Matchup.from_json(json)
# print the JSON string representation of the object
print Matchup.to_json()

# convert the object into a dict
matchup_dict = matchup_instance.to_dict()
# create an instance of Matchup from a dict
matchup_from_dict = Matchup.from_dict(matchup_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


