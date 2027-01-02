# EmailSendResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **String** | Id of the message to the first recipient. | 
**queued_at** | **String** |  | 
**status** | [**models::EmailSendResponseStatusEnum**](EmailSendResponseStatusEnum.md) | Partial means that some recipients were refused. See messages.  * `queued` - queued * `partial` - partial | 
**messages** | [**Vec<models::SentMessage>**](SentMessage.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


