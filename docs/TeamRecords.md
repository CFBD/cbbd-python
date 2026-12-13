# TeamRecords


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **float** |  | 
**team_id** | **float** |  | 
**team** | **str** |  | 
**conference** | **str** |  | 
**unknown_eligibility_games** | **float** |  | 
**total** | [**TeamRecord**](TeamRecord.md) |  | 
**conference_games** | [**TeamRecord**](TeamRecord.md) |  | 
**home_games** | [**TeamRecord**](TeamRecord.md) |  | 
**away_games** | [**TeamRecord**](TeamRecord.md) |  | 
**neutral_site_games** | [**TeamRecord**](TeamRecord.md) |  | 
**regular_season** | [**TeamRecord**](TeamRecord.md) |  | 
**postseason** | [**TeamRecord**](TeamRecord.md) |  | 
**unknown_conference_games** | **float** |  | 
**unknown_location_games** | **float** |  | 
**score_conflict_games** | **float** |  | 
**complete** | **bool** |  | 

## Example

```python
from cbbd.models.team_records import TeamRecords

# TODO update the JSON string below
json = "{}"
# create an instance of TeamRecords from a JSON string
team_records_instance = TeamRecords.from_json(json)
# print the JSON string representation of the object
print TeamRecords.to_json()

# convert the object into a dict
team_records_dict = team_records_instance.to_dict()
# create an instance of TeamRecords from a dict
team_records_from_dict = TeamRecords.from_dict(team_records_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


