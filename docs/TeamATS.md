# TeamATS


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **float** |  | 
**team_id** | **float** |  | 
**team** | **str** |  | 
**conference** | **str** |  | 
**unknown_eligibility_games** | **float** |  | 
**games** | **float** |  | 
**ats_wins** | **float** |  | 
**ats_losses** | **float** |  | 
**ats_pushes** | **float** |  | 
**avg_cover_margin** | **float** |  | 
**eligible_games** | **float** |  | 
**unusable_result_games** | **float** |  | 
**missing_spread_games** | **float** |  | 
**provider_counts** | [**List[TeamATSProviderCountsInner]**](TeamATSProviderCountsInner.md) |  | 

## Example

```python
from cbbd.models.team_ats import TeamATS

# TODO update the JSON string below
json = "{}"
# create an instance of TeamATS from a JSON string
team_ats_instance = TeamATS.from_json(json)
# print the JSON string representation of the object
print TeamATS.to_json()

# convert the object into a dict
team_ats_dict = team_ats_instance.to_dict()
# create an instance of TeamATS from a dict
team_ats_from_dict = TeamATS.from_dict(team_ats_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


