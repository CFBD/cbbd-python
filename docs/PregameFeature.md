# PregameFeature


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**team** | [**PregameTeam**](PregameTeam.md) |  | 
**opponent** | [**PregameTeam**](PregameTeam.md) |  | 
**record** | [**PregameFeatureRecord**](PregameFeatureRecord.md) |  | 
**efficiency** | [**PregameFeatureEfficiency**](PregameFeatureEfficiency.md) |  | 
**recent** | [**PregameFeatureRecent**](PregameFeatureRecent.md) |  | 
**rest** | [**PregameRest**](PregameRest.md) |  | 
**ratings** | [**PregameRatings**](PregameRatings.md) |  | 
**start_elo** | **float** |  | 
**market** | [**PregameFeatureMarket**](PregameFeatureMarket.md) |  | 
**issues** | [**List[PregameFeatureIssuesInner]**](PregameFeatureIssuesInner.md) |  | 
**game_id** | **float** |  | 
**team_id** | **float** |  | 
**opponent_id** | **float** |  | 
**season** | **float** |  | 
**season_type** | **str** |  | 
**tipoff** | **str** |  | 
**basketball_date** | **str** |  | 
**is_home** | **bool** |  | 
**neutral_site** | **bool** |  | 
**conference_game** | **bool** |  | 
**venue_id** | **float** |  | 
**origin** | **str** |  | 
**observed_at** | **str** |  | 
**written_at** | **str** |  | 
**target_at** | **str** |  | 
**cutoff_at** | **str** |  | 

## Example

```python
from cbbd.models.pregame_feature import PregameFeature

# TODO update the JSON string below
json = "{}"
# create an instance of PregameFeature from a JSON string
pregame_feature_instance = PregameFeature.from_json(json)
# print the JSON string representation of the object
print PregameFeature.to_json()

# convert the object into a dict
pregame_feature_dict = pregame_feature_instance.to_dict()
# create an instance of PregameFeature from a dict
pregame_feature_from_dict = PregameFeature.from_dict(pregame_feature_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


