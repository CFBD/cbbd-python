# PreviewTeamEfficiency


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**defense** | [**PregameFactors**](PregameFactors.md) |  | 
**offense** | [**PregameFactors**](PregameFactors.md) |  | 
**pace_games** | **float** |  | 
**pace** | **float** |  | 
**coverage** | [**Coverage**](Coverage.md) |  | 

## Example

```python
from cbbd.models.preview_team_efficiency import PreviewTeamEfficiency

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewTeamEfficiency from a JSON string
preview_team_efficiency_instance = PreviewTeamEfficiency.from_json(json)
# print the JSON string representation of the object
print PreviewTeamEfficiency.to_json()

# convert the object into a dict
preview_team_efficiency_dict = preview_team_efficiency_instance.to_dict()
# create an instance of PreviewTeamEfficiency from a dict
preview_team_efficiency_from_dict = PreviewTeamEfficiency.from_dict(preview_team_efficiency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


