# PreviewPlayer


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**athlete_id** | **float** |  | 
**name** | **str** |  | 
**games** | **float** |  | 
**minutes** | **float** |  | 
**minutes_per_game** | **float** |  | 
**points_per_game** | **float** |  | 
**usage_pct** | **float** |  | 
**usage_games** | **float** |  | 

## Example

```python
from cbbd.models.preview_player import PreviewPlayer

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewPlayer from a JSON string
preview_player_instance = PreviewPlayer.from_json(json)
# print the JSON string representation of the object
print PreviewPlayer.to_json()

# convert the object into a dict
preview_player_dict = preview_player_instance.to_dict()
# create an instance of PreviewPlayer from a dict
preview_player_from_dict = PreviewPlayer.from_dict(preview_player_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


