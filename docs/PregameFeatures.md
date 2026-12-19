# PregameFeatures


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **float** |  | 
**availability** | **str** |  | 
**reason** | **str** |  | 
**rows** | [**List[PregameFeature]**](PregameFeature.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from cbbd.models.pregame_features import PregameFeatures

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFeatures from a JSON string
pregame_features_instance = PregameFeatures.from_json(json)
# print the JSON string representation of the object
print PregameFeatures.to_json()

# convert the object into a dict
pregame_features_dict = pregame_features_instance.to_dict()
# create an instance of PregameFeatures from a dict
pregame_features_from_dict = PregameFeatures.from_dict(pregame_features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


