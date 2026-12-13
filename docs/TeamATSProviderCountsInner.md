# TeamATSProviderCountsInner


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**games** | **float** |  | 
**provider** | **str** |  | 
**provider_id** | **float** |  | 

## Example

```python
from cbbd.models.team_ats_provider_counts_inner import TeamATSProviderCountsInner

# TODO update the JSON string below
json = "{}"
# create an instance of TeamATSProviderCountsInner from a JSON string
team_ats_provider_counts_inner_instance = TeamATSProviderCountsInner.from_json(json)
# print the JSON string representation of the object
print TeamATSProviderCountsInner.to_json()

# convert the object into a dict
team_ats_provider_counts_inner_dict = team_ats_provider_counts_inner_instance.to_dict()
# create an instance of TeamATSProviderCountsInner from a dict
team_ats_provider_counts_inner_from_dict = TeamATSProviderCountsInner.from_dict(team_ats_provider_counts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


