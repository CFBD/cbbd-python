# TeamRatingHistory


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **int** |  | 
**var_date** | **str** | UTC rating date (YYYY-MM-DD). Includes completed games that tipped off before 10:00 UTC on this date. | 
**team_id** | **int** |  | 
**team** | **str** |  | 
**conference** | **str** |  | 
**series** | **str** | &#x60;published&#x60; rows were captured by the daily job. &#x60;replay&#x60; rows were rebuilt later and may include late results or corrections. | 
**games** | **int** | Games used in the adjusted efficiency ratings. Zero for SRS-only rows. | 
**offensive_rating** | **float** |  | 
**defensive_rating** | **float** |  | 
**net_rating** | **float** |  | 
**srs** | **float** |  | 
**rankings** | [**TeamRatingHistoryRankings**](TeamRatingHistoryRankings.md) |  | 
**net_rating_change** | [**TeamRatingHistoryNetRatingChange**](TeamRatingHistoryNetRatingChange.md) |  | 

## Example

```python
from cbbd.models.team_rating_history import TeamRatingHistory

# TODO update the JSON string below
json = "{}"
# create an instance of TeamRatingHistory from a JSON string
team_rating_history_instance = TeamRatingHistory.from_json(json)
# print the JSON string representation of the object
print TeamRatingHistory.to_json()

# convert the object into a dict
team_rating_history_dict = team_rating_history_instance.to_dict()
# create an instance of TeamRatingHistory from a dict
team_rating_history_from_dict = TeamRatingHistory.from_dict(team_rating_history_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


