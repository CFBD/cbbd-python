# GameParticipant


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**team_id** | **float** |  | 
**school** | **str** |  | 
**source_id** | **str** |  | 
**conference_id** | **float** |  | 
**conference** | **str** |  | 
**member** | **bool** |  | 
**seed** | **float** |  | 
**rank** | **float** |  | 
**poll_state** | **str** |  | 
**points** | **float** |  | 

## Example

```python
from cbbd.models.game_participant import GameParticipant

# TODO update the JSON string below
json = "{}"
# create an instance of GameParticipant from a JSON string
game_participant_instance = GameParticipant.from_json(json)
# print the JSON string representation of the object
print GameParticipant.to_json()

# convert the object into a dict
game_participant_dict = game_participant_instance.to_dict()
# create an instance of GameParticipant from a dict
game_participant_from_dict = GameParticipant.from_dict(game_participant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


