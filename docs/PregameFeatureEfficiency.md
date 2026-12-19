# PregameFeatureEfficiency


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**defense** | [**PregameFactors**](PregameFactors.md) |  | 
**offense** | [**PregameFactors**](PregameFactors.md) |  | 
**pace** | **float** |  | 
**pace_games** | **float** |  | 
**covered_games** | **float** |  | 

## Example

```python
from cbbd.models.pregame_feature_efficiency import PregameFeatureEfficiency

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFeatureEfficiency from a JSON string
pregame_feature_efficiency_instance = PregameFeatureEfficiency.from_json(json)
# print the JSON string representation of the object
print PregameFeatureEfficiency.to_json()

# convert the object into a dict
pregame_feature_efficiency_dict = pregame_feature_efficiency_instance.to_dict()
# create an instance of PregameFeatureEfficiency from a dict
pregame_feature_efficiency_from_dict = PregameFeatureEfficiency.from_dict(pregame_feature_efficiency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


