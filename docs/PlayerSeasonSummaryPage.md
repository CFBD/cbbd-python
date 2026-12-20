# PlayerSeasonSummaryPage


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **int** |  | 
**rows** | [**List[PlayerSeasonSummary]**](PlayerSeasonSummary.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from cbbd.models.player_season_summary_page import PlayerSeasonSummaryPage

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerSeasonSummaryPage from a JSON string
player_season_summary_page_instance = PlayerSeasonSummaryPage.from_json(json)
# print the JSON string representation of the object
print PlayerSeasonSummaryPage.to_json()

# convert the object into a dict
player_season_summary_page_dict = player_season_summary_page_instance.to_dict()
# create an instance of PlayerSeasonSummaryPage from a dict
player_season_summary_page_from_dict = PlayerSeasonSummaryPage.from_dict(player_season_summary_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


