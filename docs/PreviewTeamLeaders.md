# PreviewTeamLeaders


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**usage** | [**List[PreviewPlayer]**](PreviewPlayer.md) |  | 
**scorers** | [**List[PreviewPlayer]**](PreviewPlayer.md) |  | 
**coverage** | [**Coverage**](Coverage.md) |  | 

## Example

```python
from cbbd.models.preview_team_leaders import PreviewTeamLeaders

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewTeamLeaders from a JSON string
preview_team_leaders_instance = PreviewTeamLeaders.from_json(json)
# print the JSON string representation of the object
print PreviewTeamLeaders.to_json()

# convert the object into a dict
preview_team_leaders_dict = preview_team_leaders_instance.to_dict()
# create an instance of PreviewTeamLeaders from a dict
preview_team_leaders_from_dict = PreviewTeamLeaders.from_dict(preview_team_leaders_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


