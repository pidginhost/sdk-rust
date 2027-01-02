# SendingDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | [readonly]
**name** | **String** |  | [readonly]
**status** | [**models::SendingDomainStatusEnum**](SendingDomainStatusEnum.md) |  | [readonly]
**dns_source** | [**models::DnsSourceEnum**](DnsSourceEnum.md) |  | [readonly]
**use_inbound** | **bool** |  | [readonly]
**dkim_selector** | **String** |  | [readonly]
**dkim_record** | **String** | Required. TXT value for <dkim_selector>._domainkey.<name>. | [readonly]
**dkim_previous_selector** | **String** |  | [readonly]
**dkim_previous_retire_at** | Option<**String**> |  | [readonly]
**return_path_record** | **String** | Required. CNAME target for psrp.<name>. | [readonly]
**spf_record** | **String** | Always empty. Keep your own SPF record as it is. | [readonly]
**dmarc_record** | **String** | Optional. TXT value for _dmarc.<name> if neither it nor a parent domain has a DMARC policy. | [readonly]
**verified_at** | Option<**String**> |  | [readonly]
**last_check_at** | Option<**String**> |  | [readonly]
**last_check_errors** | **Vec<String>** |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


