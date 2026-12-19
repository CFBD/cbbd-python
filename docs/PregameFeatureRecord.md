# PregameFeatureRecord


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**games** | **float** |  | 
**wins** | **float** |  | 
**losses** | **float** |  | 
**unresolved** | **float** |  | 
**score_conflicts** | **float** |  | 

## Example

```python
from cbbd.models.pregame_feature_record import PregameFeatureRecord

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFeatureRecord from a JSON string
pregame_feature_record_instance = PregameFeatureRecord.from_json(json)
# print the JSON string representation of the object
print PregameFeatureRecord.to_json()

# convert the object into a dict
pregame_feature_record_dict = pregame_feature_record_instance.to_dict()
# create an instance of PregameFeatureRecord from a dict
pregame_feature_record_from_dict = PregameFeatureRecord.from_dict(pregame_feature_record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


