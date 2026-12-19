# PreviewMeeting


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **float** |  | 
**season** | **float** |  | 
**basketball_date** | **str** |  | 
**home_team_id** | **float** |  | 
**team1_id** | **float** |  | 
**team2_id** | **float** |  | 
**team1_score** | **float** |  | 
**team2_score** | **float** |  | 
**winner_id** | **float** |  | 
**neutral_site** | **bool** |  | 
**score_conflict** | **bool** |  | 
**opponent_name** | **str** |  | 

## Example

```python
from cbbd.models.preview_meeting import PreviewMeeting

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewMeeting from a JSON string
preview_meeting_instance = PreviewMeeting.from_json(json)
# print the JSON string representation of the object
print PreviewMeeting.to_json()

# convert the object into a dict
preview_meeting_dict = preview_meeting_instance.to_dict()
# create an instance of PreviewMeeting from a dict
preview_meeting_from_dict = PreviewMeeting.from_dict(preview_meeting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


