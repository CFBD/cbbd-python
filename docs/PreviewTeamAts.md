# PreviewTeamAts


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unusable_result_games** | **float** |  | 
**missing_spread_games** | **float** |  | 
**ats_pushes** | **float** |  | 
**ats_losses** | **float** |  | 
**ats_wins** | **float** |  | 
**games** | **float** |  | 
**eligible_games** | **float** |  | 

## Example

```python
from cbbd.models.preview_team_ats import PreviewTeamAts

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewTeamAts from a JSON string
preview_team_ats_instance = PreviewTeamAts.from_json(json)
# print the JSON string representation of the object
print PreviewTeamAts.to_json()

# convert the object into a dict
preview_team_ats_dict = preview_team_ats_instance.to_dict()
# create an instance of PreviewTeamAts from a dict
preview_team_ats_from_dict = PreviewTeamAts.from_dict(preview_team_ats_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


