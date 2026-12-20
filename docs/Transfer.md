# Transfer


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**athlete_id** | **int** | CBBD athlete ID, or null if the player could not be matched. | 
**match_method** | **str** | Both rosters confirm exact_both and normalized_both matches. An exact_origin match uses only the origin roster. A manual match was reviewed. | 
**transfer_date** | **datetime** | Portal event time in UTC. May reflect a status change. | 
**joining_season** | **int** | Expected season at the destination, usually the year after the portal cycle. | 
**destination_source** | **str** | Whether the destination was reported or inferred from the roster. | 
**id** | **int** |  | 
**source_id** | **str** |  | 
**year** | **int** |  | 
**first_name** | **str** |  | 
**last_name** | **str** |  | 
**position** | **str** |  | 
**origin** | [**RecruitCommittedTo**](RecruitCommittedTo.md) |  | 
**destination** | [**RecruitCommittedTo**](RecruitCommittedTo.md) |  | 
**eligibility** | [**TransferEligibility**](TransferEligibility.md) |  | 
**years_remaining** | **int** |  | 
**stars** | **int** |  | 
**rating** | **float** |  | 

## Example

```python
from cbbd.models.transfer import Transfer

# TODO update the JSON string below
json = "{}"
# create an instance of Transfer from a JSON string
transfer_instance = Transfer.from_json(json)
# print the JSON string representation of the object
print Transfer.to_json()

# convert the object into a dict
transfer_dict = transfer_instance.to_dict()
# create an instance of Transfer from a dict
transfer_from_dict = Transfer.from_dict(transfer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


