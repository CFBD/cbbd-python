# PlayerSeasonSummaryWinShares


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_per40** | **float** |  | 
**total** | **float** |  | 
**defensive** | **float** |  | 
**offensive** | **float** |  | 

## Example

```python
from cbbd.models.player_season_summary_win_shares import PlayerSeasonSummaryWinShares

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonSummaryWinShares from a JSON string
player_season_summary_win_shares_instance = PlayerSeasonSummaryWinShares.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonSummaryWinShares.to_json()

# convert the object into a dict
player_season_summary_win_shares_dict = player_season_summary_win_shares_instance.to_dict()
# create an instance of PlayerSeasonSummaryWinShares from a dict
player_season_summary_win_shares_from_dict = PlayerSeasonSummaryWinShares.from_dict(player_season_summary_win_shares_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


