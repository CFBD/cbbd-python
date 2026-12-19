# ScheduleGame


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **float** |  | 
**season** | **float** |  | 
**season_label** | **str** |  | 
**season_type** | **str** |  | 
**basketball_date** | **str** |  | 
**tipoff** | **str** |  | 
**start_time_tbd** | **bool** |  | 
**status** | **str** |  | 
**status_checked_at** | **str** |  | 
**neutral_site** | **bool** |  | 
**conference_game** | **bool** |  | 
**tournament** | **str** |  | 
**venue** | [**ScheduleGameVenue**](ScheduleGameVenue.md) |  | 
**home** | [**GameParticipant**](GameParticipant.md) |  | 
**away** | [**GameParticipant**](GameParticipant.md) |  | 
**poll_date** | **str** |  | 
**detail_reason** | **str** |  | 
**broadcasts** | [**List[ScheduleGameBroadcastsInner]**](ScheduleGameBroadcastsInner.md) |  | 
**market** | [**ScheduleGameMarket**](ScheduleGameMarket.md) |  | 
**issues** | [**List[GameIssue]**](GameIssue.md) |  | 

## Example

```python
from cbbd.models.schedule_game import ScheduleGame

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduleGame from a JSON string
schedule_game_instance = ScheduleGame.from_json(json)
# print the JSON string representation of the object
print ScheduleGame.to_json()

# convert the object into a dict
schedule_game_dict = schedule_game_instance.to_dict()
# create an instance of ScheduleGame from a dict
schedule_game_from_dict = ScheduleGame.from_dict(schedule_game_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


