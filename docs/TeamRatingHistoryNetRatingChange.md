# TeamRatingHistoryNetRatingChange

Change in net rating from 1, 7, and 30 days earlier. Null when no earlier snapshot exists.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**thirty_days** | **float** |  | 
**seven_days** | **float** |  | 
**one_day** | **float** |  | 

## Example

```python
from cbbd.models.team_rating_history_net_rating_change import TeamRatingHistoryNetRatingChange

# TODO update the JSON string below
json = "{}"
# create an instance of TeamRatingHistoryNetRatingChange from a JSON string
team_rating_history_net_rating_change_instance = TeamRatingHistoryNetRatingChange.from_json(json)
# print the JSON string representation of the object
print TeamRatingHistoryNetRatingChange.to_json()

# convert the object into a dict
team_rating_history_net_rating_change_dict = team_rating_history_net_rating_change_instance.to_dict()
# create an instance of TeamRatingHistoryNetRatingChange from a dict
team_rating_history_net_rating_change_from_dict = TeamRatingHistoryNetRatingChange.from_dict(team_rating_history_net_rating_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


