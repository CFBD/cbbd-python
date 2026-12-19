# PregameRest


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**previous_game_id** | **float** |  | 
**previous_date** | **str** |  | 
**days** | **float** |  | 
**back_to_back** | **bool** |  | 

## Example

```python
from cbbd.models.pregame_rest import PregameRest

# TODO update the JSON string below
json = "{}"
# create an instance of PregameRest from a JSON string
pregame_rest_instance = PregameRest.from_json(json)
# print the JSON string representation of the object
print PregameRest.to_json()

# convert the object into a dict
pregame_rest_dict = pregame_rest_instance.to_dict()
# create an instance of PregameRest from a dict
pregame_rest_from_dict = PregameRest.from_dict(pregame_rest_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


