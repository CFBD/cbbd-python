# PregameTeam


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**member** | **bool** |  | 
**conference_id** | **float** |  | 
**conference** | **str** |  | 

## Example

```python
from cbbd.models.pregame_team import PregameTeam

# TODO update the JSON string below
json = "{}"
# create an instance of PregameTeam from a JSON string
pregame_team_instance = PregameTeam.from_json(json)
# print the JSON string representation of the object
print PregameTeam.to_json()

# convert the object into a dict
pregame_team_dict = pregame_team_instance.to_dict()
# create an instance of PregameTeam from a dict
pregame_team_from_dict = PregameTeam.from_dict(pregame_team_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


