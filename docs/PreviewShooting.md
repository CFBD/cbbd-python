# PreviewShooting


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**Coverage**](Coverage.md) |  | 
**tracked_attempts** | **float** |  | 
**buckets** | [**List[ShotBucket]**](ShotBucket.md) |  | 

## Example

```python
from cbbd.models.preview_shooting import PreviewShooting

# TODO update the JSON string below
json = "{}"
# create an instance of PreviewShooting from a JSON string
preview_shooting_instance = PreviewShooting.from_json(json)
# print the JSON string representation of the object
print PreviewShooting.to_json()

# convert the object into a dict
preview_shooting_dict = preview_shooting_instance.to_dict()
# create an instance of PreviewShooting from a dict
preview_shooting_from_dict = PreviewShooting.from_dict(preview_shooting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


