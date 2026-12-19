# PregameFeatureMarket


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unverified_total** | **float** |  | 
**unverified_spread** | **float** |  | 
**observed_at** | **str** |  | 
**total** | **float** |  | 
**spread** | **float** |  | 
**provider** | **str** |  | 
**provider_id** | **float** |  | 
**timing** | **str** |  | 

## Example

```python
from cbbd.models.pregame_feature_market import PregameFeatureMarket

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFeatureMarket from a JSON string
pregame_feature_market_instance = PregameFeatureMarket.from_json(json)
# print the JSON string representation of the object
print PregameFeatureMarket.to_json()

# convert the object into a dict
pregame_feature_market_dict = pregame_feature_market_instance.to_dict()
# create an instance of PregameFeatureMarket from a dict
pregame_feature_market_from_dict = PregameFeatureMarket.from_dict(pregame_feature_market_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


