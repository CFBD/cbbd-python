# ScheduleGameMarket


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quote_at** | **str** |  | 
**away_moneyline** | **float** |  | 
**home_moneyline** | **float** |  | 
**total** | **float** |  | 
**home_spread** | **float** |  | 
**provider** | **str** |  | 
**provider_id** | **float** |  | 

## Example

```python
from cbbd.models.schedule_game_market import ScheduleGameMarket

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduleGameMarket from a JSON string
schedule_game_market_instance = ScheduleGameMarket.from_json(json)
# print the JSON string representation of the object
print ScheduleGameMarket.to_json()

# convert the object into a dict
schedule_game_market_dict = schedule_game_market_instance.to_dict()
# create an instance of ScheduleGameMarket from a dict
schedule_game_market_from_dict = ScheduleGameMarket.from_dict(schedule_game_market_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


