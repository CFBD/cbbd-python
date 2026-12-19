# GameDetails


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

## Example

```python
from cbbd.models.game_details import GameDetails

# TODO update the JSON string below
json = "{}"
# create an instance of GameDetails from a JSON string
game_details_instance = GameDetails.from_json(json)
# print the JSON string representation of the object
print GameDetails.to_json()

# convert the object into a dict
game_details_dict = game_details_instance.to_dict()
# create an instance of GameDetails from a dict
game_details_from_dict = GameDetails.from_dict(game_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


