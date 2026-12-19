# ScheduleGameVenue


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**city** | **str** |  | 
**name** | **str** |  | 
**id** | **float** |  | 

## Example

```python
from cbbd.models.schedule_game_venue import ScheduleGameVenue

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduleGameVenue from a JSON string
schedule_game_venue_instance = ScheduleGameVenue.from_json(json)
# print the JSON string representation of the object
print ScheduleGameVenue.to_json()

# convert the object into a dict
schedule_game_venue_dict = schedule_game_venue_instance.to_dict()
# create an instance of ScheduleGameVenue from a dict
schedule_game_venue_from_dict = ScheduleGameVenue.from_dict(schedule_game_venue_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


