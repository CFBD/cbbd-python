# TeamRatingHistoryRankings


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**net** | **int** |  | 
**defense** | **int** |  | 
**offense** | **int** |  | 

## Example

```python
from cbbd.models.team_rating_history_rankings import TeamRatingHistoryRankings

# TODO update the JSON string below
json = "{}"
# create an instance of TeamRatingHistoryRankings from a JSON string
team_rating_history_rankings_instance = TeamRatingHistoryRankings.from_json(json)
# print the JSON string representation of the object
print TeamRatingHistoryRankings.to_json()

# convert the object into a dict
team_rating_history_rankings_dict = team_rating_history_rankings_instance.to_dict()
# create an instance of TeamRatingHistoryRankings from a dict
team_rating_history_rankings_from_dict = TeamRatingHistoryRankings.from_dict(team_rating_history_rankings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


