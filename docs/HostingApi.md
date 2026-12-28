# \HostingApi

All URIs are relative to *https://www.pidginhost.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**hosting_hosting_change_password_create**](HostingApi.md#hosting_hosting_change_password_create) | **POST** /api/hosting/hosting/{id}/change-password/ | 
[**hosting_hosting_list**](HostingApi.md#hosting_hosting_list) | **GET** /api/hosting/hosting/ | 
[**hosting_hosting_retrieve**](HostingApi.md#hosting_hosting_retrieve) | **GET** /api/hosting/hosting/{id}/ | 
[**hosting_hosting_revisions_retrieve**](HostingApi.md#hosting_hosting_revisions_retrieve) | **GET** /api/hosting/hosting/{id}/revisions/ | 
[**hosting_hosting_revisions_update**](HostingApi.md#hosting_hosting_revisions_update) | **PUT** /api/hosting/hosting/{id}/revisions/ | 
[**hosting_hosting_sites_create**](HostingApi.md#hosting_hosting_sites_create) | **POST** /api/hosting/hosting/{id}/sites/ | 
[**hosting_hosting_sites_deploys_create**](HostingApi.md#hosting_hosting_sites_deploys_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/deploys/ | 
[**hosting_hosting_sites_deploys_retrieve**](HostingApi.md#hosting_hosting_sites_deploys_retrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/deploys/{deploy_id}/ | 
[**hosting_hosting_sites_destroy**](HostingApi.md#hosting_hosting_sites_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**hosting_hosting_sites_inventory_create**](HostingApi.md#hosting_hosting_sites_inventory_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/inventory/ | 
[**hosting_hosting_sites_list**](HostingApi.md#hosting_hosting_sites_list) | **GET** /api/hosting/hosting/{id}/sites/ | 
[**hosting_hosting_sites_names_create**](HostingApi.md#hosting_hosting_sites_names_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
[**hosting_hosting_sites_names_destroy**](HostingApi.md#hosting_hosting_sites_names_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/ | 
[**hosting_hosting_sites_names_list**](HostingApi.md#hosting_hosting_sites_names_list) | **GET** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
[**hosting_hosting_sites_names_prove_create**](HostingApi.md#hosting_hosting_sites_names_prove_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/prove/ | 
[**hosting_hosting_sites_partial_update**](HostingApi.md#hosting_hosting_sites_partial_update) | **PATCH** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**hosting_hosting_sites_releases_activate_create**](HostingApi.md#hosting_hosting_sites_releases_activate_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/activate/ | 
[**hosting_hosting_sites_releases_destroy**](HostingApi.md#hosting_hosting_sites_releases_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/ | 
[**hosting_hosting_sites_releases_list**](HostingApi.md#hosting_hosting_sites_releases_list) | **GET** /api/hosting/hosting/{id}/sites/{domain}/releases/ | 
[**hosting_hosting_sites_retrieve**](HostingApi.md#hosting_hosting_sites_retrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**hosting_hosting_sites_tokens_create**](HostingApi.md#hosting_hosting_sites_tokens_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
[**hosting_hosting_sites_tokens_destroy**](HostingApi.md#hosting_hosting_sites_tokens_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/tokens/{token_id}/ | 
[**hosting_hosting_sites_tokens_list**](HostingApi.md#hosting_hosting_sites_tokens_list) | **GET** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
[**hosting_hosting_upgrade_options_retrieve**](HostingApi.md#hosting_hosting_upgrade_options_retrieve) | **GET** /api/hosting/hosting/{id}/upgrade-options/ | 
[**hosting_hosting_usage_retrieve**](HostingApi.md#hosting_hosting_usage_retrieve) | **GET** /api/hosting/hosting/{id}/usage/ | 



## hosting_hosting_change_password_create

> models::HostingChangePasswordResponse hosting_hosting_change_password_create(id, change_password_request)


Change the cPanel password for this hosting service.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | A unique integer value identifying this service. | [required] |
**change_password_request** | [**ChangePasswordRequest**](ChangePasswordRequest.md) |  | [required] |

### Return type

[**models::HostingChangePasswordResponse**](HostingChangePasswordResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_list

> models::PaginatedHostingServiceList hosting_hosting_list(page, r#type)


List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**i32**> | A page number within the paginated result set. |  |
**r#type** | Option<**String**> |  |  |[default to web]

### Return type

[**models::PaginatedHostingServiceList**](PaginatedHostingServiceList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_retrieve

> models::HostingService hosting_hosting_retrieve(id)


List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | A unique integer value identifying this service. | [required] |

### Return type

[**models::HostingService**](HostingService.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_revisions_retrieve

> models::StaticRevisions hosting_hosting_revisions_retrieve(id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::StaticRevisions**](StaticRevisions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_revisions_update

> models::StaticRevisions hosting_hosting_revisions_update(id, change_static_revisions_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**change_static_revisions_request** | [**ChangeStaticRevisionsRequest**](ChangeStaticRevisionsRequest.md) |  | [required] |

### Return type

[**models::StaticRevisions**](StaticRevisions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_create

> models::StaticSite hosting_hosting_sites_create(id, add_static_site_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**add_static_site_request** | [**AddStaticSiteRequest**](AddStaticSiteRequest.md) |  | [required] |

### Return type

[**models::StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_deploys_create

> models::StaticTicket hosting_hosting_sites_deploys_create(domain, id, open_static_deploy_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**open_static_deploy_request** | [**OpenStaticDeployRequest**](OpenStaticDeployRequest.md) |  | [required] |

### Return type

[**models::StaticTicket**](StaticTicket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_deploys_retrieve

> models::StaticDeploy hosting_hosting_sites_deploys_retrieve(deploy_id, domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**deploy_id** | **String** |  | [required] |
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::StaticDeploy**](StaticDeploy.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_destroy

> hosting_hosting_sites_destroy(domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_inventory_create

> models::StaticInventory hosting_hosting_sites_inventory_create(domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::StaticInventory**](StaticInventory.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_list

> models::StaticSiteList hosting_hosting_sites_list(id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::StaticSiteList**](StaticSiteList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_names_create

> models::StaticName hosting_hosting_sites_names_create(domain, id, add_static_name_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**add_static_name_request** | [**AddStaticNameRequest**](AddStaticNameRequest.md) |  | [required] |

### Return type

[**models::StaticName**](StaticName.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_names_destroy

> hosting_hosting_sites_names_destroy(domain, id, name)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**name** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_names_list

> models::StaticNameList hosting_hosting_sites_names_list(domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::StaticNameList**](StaticNameList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_names_prove_create

> models::StaticName hosting_hosting_sites_names_prove_create(domain, id, name)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**name** | **String** |  | [required] |

### Return type

[**models::StaticName**](StaticName.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_partial_update

> models::StaticSite hosting_hosting_sites_partial_update(domain, id, patched_update_static_site_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**patched_update_static_site_request** | Option<[**PatchedUpdateStaticSiteRequest**](PatchedUpdateStaticSiteRequest.md)> |  |  |

### Return type

[**models::StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_releases_activate_create

> hosting_hosting_sites_releases_activate_create(domain, id, release_id, activate_static_release_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**release_id** | **String** |  | [required] |
**activate_static_release_request** | Option<[**ActivateStaticReleaseRequest**](ActivateStaticReleaseRequest.md)> |  |  |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_releases_destroy

> hosting_hosting_sites_releases_destroy(domain, id, release_id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**release_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_releases_list

> models::StaticReleaseList hosting_hosting_sites_releases_list(domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::StaticReleaseList**](StaticReleaseList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_retrieve

> models::StaticSite hosting_hosting_sites_retrieve(domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_tokens_create

> models::CreatedStaticToken hosting_hosting_sites_tokens_create(domain, id, create_static_token_request)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**create_static_token_request** | [**CreateStaticTokenRequest**](CreateStaticTokenRequest.md) |  | [required] |

### Return type

[**models::CreatedStaticToken**](CreatedStaticToken.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_tokens_destroy

> hosting_hosting_sites_tokens_destroy(domain, id, token_id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |
**token_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_sites_tokens_list

> models::StaticTokenList hosting_hosting_sites_tokens_list(domain, id)


Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route's existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::StaticTokenList**](StaticTokenList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_upgrade_options_retrieve

> models::HostingUpgradeOptions hosting_hosting_upgrade_options_retrieve(id)


List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | A unique integer value identifying this service. | [required] |

### Return type

[**models::HostingUpgradeOptions**](HostingUpgradeOptions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## hosting_hosting_usage_retrieve

> models::HostingUsage hosting_hosting_usage_retrieve(id)


List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | A unique integer value identifying this service. | [required] |

### Return type

[**models::HostingUsage**](HostingUsage.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

