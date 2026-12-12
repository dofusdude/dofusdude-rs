# Equipment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ankama_id** | Option<**i32**> |  | [optional]
**name** | Option<**String**> |  | [optional]
**description** | Option<**String**> |  | [optional]
**r#type** | Option<[**models::TranslatedId**](TranslatedId.md)> |  | [optional]
**is_weapon** | Option<**bool**> |  | [optional]
**enhanceable** | Option<**bool**> | Whether smithmagic can modify the item, from the game's own item flag (ItemFlags.Enhanceable). | [optional]
**level** | Option<**i32**> |  | [optional]
**pods** | Option<**i32**> |  | [optional]
**image_urls** | Option<[**models::Images**](Images.md)> |  | [optional]
**effects** | Option<[**Vec<models::Effect>**](Effect.md)> |  | [optional]
**conditions** | Option<[**models::ConditionNode**](ConditionNode.md)> |  | [optional]
**recipe** | Option<[**Vec<models::Recipe>**](Recipe.md)> |  | [optional]
**parent_set** | Option<[**models::TranslatedId**](TranslatedId.md)> |  | [optional]
**combat** | Option<[**models::WeaponCombat**](WeaponCombat.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


