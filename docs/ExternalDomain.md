# ExternalDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **String** |  | [readonly]
**status** | [**models::ExternalDomainStatusEnum**](ExternalDomainStatusEnum.md) |  | [readonly]
**nameservers** | **Vec<String>** | Set exactly these at the domain's registrar. | [readonly]
**txt_name** | Option<**String**> | Name of the TXT record that also proves control. | [readonly]
**txt_value** | Option<**String**> | Value of that TXT record. | [readonly]
**ends_at** | Option<**String**> | When the domain is dropped if nothing changes. Null when it is in use. | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


