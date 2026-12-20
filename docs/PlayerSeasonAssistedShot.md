# PlayerSeasonAssistedShot


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attempted** | **float** |  | 
**made** | **float** |  | 
**pct** | **float** |  | 
**assisted** | **float** |  | 
**assisted_pct** | **float** | Percentage of made shots that were assisted. | 

## Example

```python
from cbbd.models.player_season_assisted_shot import PlayerSeasonAssistedShot

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonAssistedShot from a JSON string
player_season_assisted_shot_instance = PlayerSeasonAssistedShot.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonAssistedShot.to_json()

# convert the object into a dict
player_season_assisted_shot_dict = player_season_assisted_shot_instance.to_dict()
# create an instance of PlayerSeasonAssistedShot from a dict
player_season_assisted_shot_from_dict = PlayerSeasonAssistedShot.from_dict(player_season_assisted_shot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


