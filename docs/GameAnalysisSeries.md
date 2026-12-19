# GameAnalysisSeries


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meetings** | [**List[PreviewMeeting]**](PreviewMeeting.md) |  | 
**streak_wins** | **float** |  | 
**streak_team_id** | **float** |  | 
**unresolved** | **float** |  | 
**team2_wins** | **float** |  | 
**team1_wins** | **float** |  | 

## Example

```python
from cbbd.models.game_analysis_series import GameAnalysisSeries

# TODO update the JSON string below
json = "{}"
# create an instance of GameAnalysisSeries from a JSON string
game_analysis_series_instance = GameAnalysisSeries.from_json(json)
# print the JSON string representation of the object
print GameAnalysisSeries.to_json()

# convert the object into a dict
game_analysis_series_dict = game_analysis_series_instance.to_dict()
# create an instance of GameAnalysisSeries from a dict
game_analysis_series_from_dict = GameAnalysisSeries.from_dict(game_analysis_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


