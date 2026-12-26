# HttpRouteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**namespace** | Option<**String**> |  | [optional]
**hostnames** | **Vec<String>** | List of hostnames to route (e.g., [\"example.com\", \"www.example.com\"]) | 
**backend_service_name** | **String** | Name of the backend Kubernetes Service | 
**backend_service_port** | **i32** | Port of the backend Service | 
**backend_namespace** | Option<**String**> | Namespace of the backend Service | [optional][default to default]
**path_prefix** | Option<**String**> | Path prefix to match (default: /) | [optional][default to /]
**enable_tls** | Option<**bool**> | Attach the route to the Gateway listener named https. New clusters do not have one: add it with your own certificate first, as the cluster documentation shows. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


