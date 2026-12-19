# PreviewTeamRest


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**previous_game_id** | **float** |  | 
**previous_date** | **str** |  | 
**days** | **float** |  | 
**back_to_back** | **bool** |  | 
**provisional** | **bool** |  | 

## Example

```python
from cbbd.models.preview_team_rest import PreviewTeamRest

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewTeamRest from a JSON string
preview_team_rest_instance = PreviewTeamRest.from_json(json)
# print the JSON string representation of the object
print PreviewTeamRest.to_json()

# convert the object into a dict
preview_team_rest_dict = preview_team_rest_instance.to_dict()
# create an instance of PreviewTeamRest from a dict
preview_team_rest_from_dict = PreviewTeamRest.from_dict(preview_team_rest_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


