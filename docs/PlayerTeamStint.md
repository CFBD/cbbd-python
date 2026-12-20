# PlayerTeamStint


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**team_id** | **int** |  | 
**team** | **str** |  | 
**start_season** | **int** |  | 
**end_season** | **int** |  | 

## Example

```python
from cbbd.models.player_team_stint import PlayerTeamStint

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerTeamStint from a JSON string
player_team_stint_instance = PlayerTeamStint.from_json(json)
# print the JSON string representation of the object
print PlayerTeamStint.to_json()

# convert the object into a dict
player_team_stint_dict = player_team_stint_instance.to_dict()
# create an instance of PlayerTeamStint from a dict
player_team_stint_from_dict = PlayerTeamStint.from_dict(player_team_stint_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


