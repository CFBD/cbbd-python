# PlayerSeasonSummaryShot


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attempted** | **float** |  | 
**made** | **float** |  | 
**pct** | **float** |  | 

## Example

```python
from cbbd.models.player_season_summary_shot import PlayerSeasonSummaryShot

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonSummaryShot from a JSON string
player_season_summary_shot_instance = PlayerSeasonSummaryShot.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonSummaryShot.to_json()

# convert the object into a dict
player_season_summary_shot_dict = player_season_summary_shot_instance.to_dict()
# create an instance of PlayerSeasonSummaryShot from a dict
player_season_summary_shot_from_dict = PlayerSeasonSummaryShot.from_dict(player_season_summary_shot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


