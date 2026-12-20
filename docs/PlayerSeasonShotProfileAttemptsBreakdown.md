# PlayerSeasonShotProfileAttemptsBreakdown

Percentage of tracked shots by shot type.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**three_point_jumpers** | **float** |  | 
**two_point_jumpers** | **float** |  | 
**tip_ins** | **float** |  | 
**layups** | **float** |  | 
**dunks** | **float** |  | 

## Example

```python
from cbbd.models.player_season_shot_profile_attempts_breakdown import PlayerSeasonShotProfileAttemptsBreakdown

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonShotProfileAttemptsBreakdown from a JSON string
player_season_shot_profile_attempts_breakdown_instance = PlayerSeasonShotProfileAttemptsBreakdown.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonShotProfileAttemptsBreakdown.to_json()

# convert the object into a dict
player_season_shot_profile_attempts_breakdown_dict = player_season_shot_profile_attempts_breakdown_instance.to_dict()
# create an instance of PlayerSeasonShotProfileAttemptsBreakdown from a dict
player_season_shot_profile_attempts_breakdown_from_dict = PlayerSeasonShotProfileAttemptsBreakdown.from_dict(player_season_shot_profile_attempts_breakdown_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


