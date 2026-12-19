# PregameFeatureRecent


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**games** | **float** |  | 
**wins** | **float** |  | 
**losses** | **float** |  | 
**unresolved** | **float** |  | 
**mean_margin** | **float** |  | 
**scored_games** | **float** |  | 

## Example

```python
from cbbd.models.pregame_feature_recent import PregameFeatureRecent

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFeatureRecent from a JSON string
pregame_feature_recent_instance = PregameFeatureRecent.from_json(json)
# print the JSON string representation of the object
print PregameFeatureRecent.to_json()

# convert the object into a dict
pregame_feature_recent_dict = pregame_feature_recent_instance.to_dict()
# create an instance of PregameFeatureRecent from a dict
pregame_feature_recent_from_dict = PregameFeatureRecent.from_dict(pregame_feature_recent_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


