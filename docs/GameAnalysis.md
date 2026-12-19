# GameAnalysis


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**broadcasts** | [**List[ScheduleGameBroadcastsInner]**](ScheduleGameBroadcastsInner.md) |  | 
**market** | [**ScheduleGameMarket**](ScheduleGameMarket.md) |  | 
**cutoff_at** | **str** |  | 
**provisional** | **bool** |  | 
**home** | [**PreviewTeam**](PreviewTeam.md) |  | 
**away** | [**PreviewTeam**](PreviewTeam.md) |  | 
**series** | [**GameAnalysisSeries**](GameAnalysisSeries.md) |  | 

## Example

```python
from cbbd.models.game_analysis import GameAnalysis

# TODO update the JSON string below
json = "{}"
# create an instance of GameAnalysis from a JSON string
game_analysis_instance = GameAnalysis.from_json(json)
# print the JSON string representation of the object
print GameAnalysis.to_json()

# convert the object into a dict
game_analysis_dict = game_analysis_instance.to_dict()
# create an instance of GameAnalysis from a dict
game_analysis_from_dict = GameAnalysis.from_dict(game_analysis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


