# GameIssue


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**section** | **str** |  | 
**reason** | **str** |  | 

## Example

```python
from cbbd.models.game_issue import GameIssue

# TODO update the JSON string below
json = "{}"
# create an instance of GameIssue from a JSON string
game_issue_instance = GameIssue.from_json(json)
# print the JSON string representation of the object
print GameIssue.to_json()

# convert the object into a dict
game_issue_dict = game_issue_instance.to_dict()
# create an instance of GameIssue from a dict
game_issue_from_dict = GameIssue.from_dict(game_issue_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


