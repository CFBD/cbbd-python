# UserInfo


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patron_level** | **float** |  | 
**tier_name** | **str** |  | 
**monthly_limit** | **float** | Advertised monthly call allowance, or null for admin accounts. | 
**remaining_calls** | **float** |  | 
**used_calls** | **float** |  | 
**reset_at** | **str** | Advertised next reset as an ISO timestamp (00:00 UTC on the first of the month). | 
**shared_pool** | **bool** | CBB and CFB share one monthly allowance. | 
**products** | **List[str]** |  | 

## Example

```python
from cbbd.models.user_info import UserInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UserInfo from a JSON string
user_info_instance = UserInfo.from_json(json)
# print the JSON string representation of the object
print UserInfo.to_json()

# convert the object into a dict
user_info_dict = user_info_instance.to_dict()
# create an instance of UserInfo from a dict
user_info_from_dict = UserInfo.from_dict(user_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


