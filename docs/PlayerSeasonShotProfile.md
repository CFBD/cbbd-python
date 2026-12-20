# PlayerSeasonShotProfile


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracked_shots** | **float** | Attributed field goal attempts, excluding free throws. | 
**assisted_pct** | **float** | Assisted field goals per 100 tracked shots. | 
**free_throw_rate** | **float** | Attributed free throw attempts per 100 tracked shots. | 
**dunks** | [**PlayerSeasonAssistedShot**](PlayerSeasonAssistedShot.md) |  | 
**layups** | [**PlayerSeasonAssistedShot**](PlayerSeasonAssistedShot.md) |  | 
**tip_ins** | [**PlayerSeasonSummaryShot**](PlayerSeasonSummaryShot.md) |  | 
**two_point_jumpers** | [**PlayerSeasonAssistedShot**](PlayerSeasonAssistedShot.md) |  | 
**three_point_jumpers** | [**PlayerSeasonAssistedShot**](PlayerSeasonAssistedShot.md) |  | 
**free_throws** | [**PlayerSeasonSummaryShot**](PlayerSeasonSummaryShot.md) |  | 
**attempts_breakdown** | [**PlayerSeasonShotProfileAttemptsBreakdown**](PlayerSeasonShotProfileAttemptsBreakdown.md) |  | 

## Example

```python
from cbbd.models.player_season_shot_profile import PlayerSeasonShotProfile

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonShotProfile from a JSON string
player_season_shot_profile_instance = PlayerSeasonShotProfile.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonShotProfile.to_json()

# convert the object into a dict
player_season_shot_profile_dict = player_season_shot_profile_instance.to_dict()
# create an instance of PlayerSeasonShotProfile from a dict
player_season_shot_profile_from_dict = PlayerSeasonShotProfile.from_dict(player_season_shot_profile_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


