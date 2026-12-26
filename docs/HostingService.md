# HostingService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**billing** | Option<[**models::ResourceBilling**](ResourceBilling.md)> |  | [readonly]
**r#type** | **String** |  | [readonly]
**panel** | **String** |  | [readonly]
**operations** | **Vec<String>** |  | [readonly]
**hosting** | Option<[**models::ServiceHostingStatus**](ServiceHostingStatus.md)> |  | [optional]
**id** | **i32** |  | [readonly]
**hostname** | **String** |  | [readonly]
**status** | [**models::ServiceStatusEnum**](ServiceStatusEnum.md) |  | [readonly]
**price** | **String** | Euro without TVA | [readonly]
**next_invoice** | **chrono::NaiveDate** |  | [readonly]
**created** | **String** |  | [readonly]
**billing_cycle** | **String** |  | [readonly]
**package_name** | Option<**String**> |  | [readonly]
**node_url** | Option<**String**> |  | [readonly]
**username** | Option<**String**> |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


