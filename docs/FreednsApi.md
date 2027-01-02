# \FreednsApi

All URIs are relative to *https://www.pidginhost.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**freedns_dns_activate_create**](FreednsApi.md#freedns_dns_activate_create) | **POST** /api/freedns/dns/activate/ | 
[**freedns_dns_add_domain_create**](FreednsApi.md#freedns_dns_add_domain_create) | **POST** /api/freedns/dns/add-domain/ | 
[**freedns_dns_add_record_create**](FreednsApi.md#freedns_dns_add_record_create) | **POST** /api/freedns/dns/add-record/ | 
[**freedns_dns_deactivate_create**](FreednsApi.md#freedns_dns_deactivate_create) | **POST** /api/freedns/dns/deactivate/ | 
[**freedns_dns_delete_record_create**](FreednsApi.md#freedns_dns_delete_record_create) | **POST** /api/freedns/dns/delete-record/ | 
[**freedns_dns_external_domains_list**](FreednsApi.md#freedns_dns_external_domains_list) | **GET** /api/freedns/dns/external-domains/ | 
[**freedns_dns_list**](FreednsApi.md#freedns_dns_list) | **GET** /api/freedns/dns/ | 
[**freedns_dns_records_list**](FreednsApi.md#freedns_dns_records_list) | **GET** /api/freedns/dns/records/ | 
[**freedns_dns_remove_domain_create**](FreednsApi.md#freedns_dns_remove_domain_create) | **POST** /api/freedns/dns/remove-domain/ | 



## freedns_dns_activate_create

> models::ActivateFreeDnsResponse freedns_dns_activate_create(activate_free_dns_request)


Activate FreeDNS for a domain. For internal domains the nameservers are changed to PidginHost NS. A default zone is created on the cPanel node.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**activate_free_dns_request** | [**ActivateFreeDnsRequest**](ActivateFreeDnsRequest.md) |  | [required] |

### Return type

[**models::ActivateFreeDnsResponse**](ActivateFreeDNSResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_add_domain_create

> models::ExternalDomain freedns_dns_add_domain_create(add_external_domain_request)


Add a domain registered elsewhere. Set the returned nameservers at its registrar, or publish the TXT record first if the domain already has working DNS. We check every ten minutes and then create the zone. Repeat the call to read the same request again.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**add_external_domain_request** | [**AddExternalDomainRequest**](AddExternalDomainRequest.md) |  | [required] |

### Return type

[**models::ExternalDomain**](ExternalDomain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_add_record_create

> models::DnsRecordMutateResponse freedns_dns_add_record_create(domain, source, dns_record_create_request)


Add or edit a DNS record. To edit an existing record, include the 'line' field with its line number. Required type-specific fields depend on 'type': A/AAAA → address; CNAME → cname; MX → preference, exchange; SRV → priority, weight, port, target; TXT → txtdata, unencoded; TYPE257 (CAA) → flag, tag, value.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** | Domain name or PK. | [required] |
**source** | **String** | 'internal' or 'external'. | [required] |
**dns_record_create_request** | [**DnsRecordCreateRequest**](DnsRecordCreateRequest.md) |  | [required] |

### Return type

[**models::DnsRecordMutateResponse**](DNSRecordMutateResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_deactivate_create

> models::DeactivateFreeDnsResponse freedns_dns_deactivate_create(deactivate_free_dns_request)


Deactivate FreeDNS for a domain. The DNS zone is removed from the cPanel node and, for internal domains, the original nameservers are restored.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**deactivate_free_dns_request** | [**DeactivateFreeDnsRequest**](DeactivateFreeDnsRequest.md) |  | [required] |

### Return type

[**models::DeactivateFreeDnsResponse**](DeactivateFreeDNSResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_delete_record_create

> models::DeleteRecordResponse freedns_dns_delete_record_create(domain, source, delete_record_request)


Delete a DNS record by its line number.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** | Domain name or PK. | [required] |
**source** | **String** | 'internal' or 'external'. | [required] |
**delete_record_request** | [**DeleteRecordRequest**](DeleteRecordRequest.md) |  | [required] |

### Return type

[**models::DeleteRecordResponse**](DeleteRecordResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_external_domains_list

> Vec<models::ExternalDomain> freedns_dns_external_domains_list()


List the domains registered elsewhere that you added, with the nameservers each one needs.

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::ExternalDomain>**](ExternalDomain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_list

> Vec<models::FreeDnsDomain> freedns_dns_list()


List all domains with active FreeDNS for the authenticated user.

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::FreeDnsDomain>**](FreeDNSDomain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_records_list

> Vec<models::DnsRecord> freedns_dns_records_list(domain, source)


List all DNS records for a domain with active FreeDNS.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** | Domain name or PK. | [required] |
**source** | **String** | 'internal' or 'external'. | [required] |

### Return type

[**Vec<models::DnsRecord>**](DNSRecord.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## freedns_dns_remove_domain_create

> models::RemoveExternalDomainResponse freedns_dns_remove_domain_create(remove_external_domain_request)


Remove a domain you added, with its DNS zone, or cancel its request.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**remove_external_domain_request** | [**RemoveExternalDomainRequest**](RemoveExternalDomainRequest.md) |  | [required] |

### Return type

[**models::RemoveExternalDomainResponse**](RemoveExternalDomainResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

