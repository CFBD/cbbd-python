# PregameFactors


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_field_goal_pct** | **float** |  | 
**turnover_pct** | **float** |  | 
**offensive_rebound_pct** | **float** |  | 
**free_throw_rate** | **float** |  | 

## Example

```python
from cbbd.models.pregame_factors import PregameFactors

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFactors from a JSON string
pregame_factors_instance = PregameFactors.from_json(json)
# print the JSON string representation of the object
print PregameFactors.to_json()

# convert the object into a dict
pregame_factors_dict = pregame_factors_instance.to_dict()
# create an instance of PregameFactors from a dict
pregame_factors_from_dict = PregameFactors.from_dict(pregame_factors_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


