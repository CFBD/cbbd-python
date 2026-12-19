# PreviewTeam


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**overall** | [**CountRecord**](CountRecord.md) |  | 
**conference** | [**CountRecord**](CountRecord.md) |  | 
**ats** | [**PreviewTeamAts**](PreviewTeamAts.md) |  | 
**recent_results** | [**List[PreviewMeeting]**](PreviewMeeting.md) |  | 
**rest** | [**PreviewTeamRest**](PreviewTeamRest.md) |  | 
**ratings** | [**PregameRatings**](PregameRatings.md) |  | 
**start_elo** | **float** |  | 
**stats_season** | **float** |  | 
**generated_at** | **str** |  | 
**efficiency** | [**PreviewTeamEfficiency**](PreviewTeamEfficiency.md) |  | 
**shooting** | [**PreviewShooting**](PreviewShooting.md) |  | 
**opponent_shooting** | [**PreviewShooting**](PreviewShooting.md) |  | 
**leaders** | [**PreviewTeamLeaders**](PreviewTeamLeaders.md) |  | 

## Example

```python
from cbbd.models.preview_team import PreviewTeam

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewTeam from a JSON string
preview_team_instance = PreviewTeam.from_json(json)
# print the JSON string representation of the object
print PreviewTeam.to_json()

# convert the object into a dict
preview_team_dict = preview_team_instance.to_dict()
# create an instance of PreviewTeam from a dict
preview_team_from_dict = PreviewTeam.from_dict(preview_team_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


