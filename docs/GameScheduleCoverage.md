# GameScheduleCoverage


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affiliation_conflicts** | **float** |  | 
**unresolved_games** | **float** |  | 
**malformed_games** | **float** |  | 
**visible_games** | **float** |  | 

## Example

```python
from cbbd.models.game_schedule_coverage import GameScheduleCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of GameScheduleCoverage from a JSON string
game_schedule_coverage_instance = GameScheduleCoverage.from_json(json)
# print the JSON string representation of the object
print GameScheduleCoverage.to_json()

# convert the object into a dict
game_schedule_coverage_dict = game_schedule_coverage_instance.to_dict()
# create an instance of GameScheduleCoverage from a dict
game_schedule_coverage_from_dict = GameScheduleCoverage.from_dict(game_schedule_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


