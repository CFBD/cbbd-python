# PregameRatings


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_date** | **str** |  | 
**var_date** | **str** |  | 
**series** | **str** |  | 
**created_at** | **str** |  | 
**created_before_cutoff** | **bool** |  | 
**games** | **float** |  | 
**offense** | **float** |  | 
**defense** | **float** |  | 
**net** | **float** |  | 
**offense_rank** | **float** |  | 
**defense_rank** | **float** |  | 
**net_rank** | **float** |  | 
**srs** | **float** |  | 

## Example

```python
from cbbd.models.pregame_ratings import PregameRatings

# TODO update the JSON string below
json = "{}"
# create an instance of PregameRatings from a JSON string
pregame_ratings_instance = PregameRatings.from_json(json)
# print the JSON string representation of the object
print PregameRatings.to_json()

# convert the object into a dict
pregame_ratings_dict = pregame_ratings_instance.to_dict()
# create an instance of PregameRatings from a dict
pregame_ratings_from_dict = PregameRatings.from_dict(pregame_ratings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


