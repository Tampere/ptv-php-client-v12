# OpenAPI\Client\OrganizationApi

An organisation is used as background information explaining which organisation is responsible for a service or a service channel or for providing a service. Each [service](#tag/service) and [service channel](#tag/service-channel) belongs to an organization.

All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archiveOrganization()**](OrganizationApi.md#archiveOrganization) | **DELETE** /api/v12/organization/{contentId} | Archive organization |
| [**archivedOrganizations()**](OrganizationApi.md#archivedOrganizations) | **GET** /api/v12/organization/archived | Get archived organizations |
| [**createOrganization()**](OrganizationApi.md#createOrganization) | **POST** /api/v12/organization/main-organization | Create organization |
| [**createOrganizationByExternalId()**](OrganizationApi.md#createOrganizationByExternalId) | **POST** /api/v12/organization/main-organization/external-id | Create organization by external id |
| [**createSubOrganization()**](OrganizationApi.md#createSubOrganization) | **POST** /api/v12/organization | Create sub organization |
| [**createSubOrganizationByExternalId()**](OrganizationApi.md#createSubOrganizationByExternalId) | **POST** /api/v12/organization/external-id | Create sub organization by external id |
| [**getOrganization()**](OrganizationApi.md#getOrganization) | **GET** /api/v12/organization/{contentId} | By content id |
| [**getOrganizationExternalIds()**](OrganizationApi.md#getOrganizationExternalIds) | **GET** /api/v12/organization/external-ids | Get external ids |
| [**organizationHierarchy()**](OrganizationApi.md#organizationHierarchy) | **GET** /api/v12/organization/hierarchy/{contentId} | Get organization hierarchy tree |
| [**searchOrganizations()**](OrganizationApi.md#searchOrganizations) | **GET** /api/v12/organization/search | Search organizations |
| [**updateOrganization()**](OrganizationApi.md#updateOrganization) | **PUT** /api/v12/organization/main-organization/{contentId} | Update organization |
| [**updateSubOrganization()**](OrganizationApi.md#updateSubOrganization) | **PUT** /api/v12/organization/{contentId} | Update sub organization |


## `archiveOrganization()`

```php
archiveOrganization($content_id)
```

Archive organization

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archiveOrganization($content_id);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->archiveOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `archivedOrganizations()`

```php
archivedOrganizations($page, $page_size, $archived_at_or_after, $organization_content_ids): \OpenAPI\Client\Model\ArchivedEntitiesResponse
```

Get archived organizations

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$archived_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$organization_content_ids = array('organization_content_ids_example'); // string[] | Filter by comma separated list of [organization](#tag/organization) content id:s

try {
    $result = $apiInstance->archivedOrganizations($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->archivedOrganizations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **archived_at_or_after** | **\DateTime**|  | |
| **organization_content_ids** | [**string[]**](../Model/string.md)| Filter by comma separated list of [organization](#tag/organization) content id:s | [optional] |

### Return type

[**\OpenAPI\Client\Model\ArchivedEntitiesResponse**](../Model/ArchivedEntitiesResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createOrganization()`

```php
createOrganization($post_main_organization_request): \OpenAPI\Client\Model\OrganizationResponse
```

Create organization

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_main_organization_request = new \OpenAPI\Client\Model\PostMainOrganizationRequest(); // \OpenAPI\Client\Model\PostMainOrganizationRequest

try {
    $result = $apiInstance->createOrganization($post_main_organization_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->createOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_main_organization_request** | [**\OpenAPI\Client\Model\PostMainOrganizationRequest**](../Model/PostMainOrganizationRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createOrganizationByExternalId()`

```php
createOrganizationByExternalId($post_main_organization_external_id_request): \OpenAPI\Client\Model\OrganizationResponse
```

Create organization by external id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_main_organization_external_id_request = new \OpenAPI\Client\Model\PostMainOrganizationExternalIdRequest(); // \OpenAPI\Client\Model\PostMainOrganizationExternalIdRequest

try {
    $result = $apiInstance->createOrganizationByExternalId($post_main_organization_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->createOrganizationByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_main_organization_external_id_request** | [**\OpenAPI\Client\Model\PostMainOrganizationExternalIdRequest**](../Model/PostMainOrganizationExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSubOrganization()`

```php
createSubOrganization($post_sub_organization_request): \OpenAPI\Client\Model\OrganizationResponse
```

Create sub organization

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_sub_organization_request = new \OpenAPI\Client\Model\PostSubOrganizationRequest(); // \OpenAPI\Client\Model\PostSubOrganizationRequest

try {
    $result = $apiInstance->createSubOrganization($post_sub_organization_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->createSubOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_sub_organization_request** | [**\OpenAPI\Client\Model\PostSubOrganizationRequest**](../Model/PostSubOrganizationRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSubOrganizationByExternalId()`

```php
createSubOrganizationByExternalId($post_sub_organization_external_id_reques): \OpenAPI\Client\Model\OrganizationResponse
```

Create sub organization by external id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_sub_organization_external_id_reques = new \OpenAPI\Client\Model\PostSubOrganizationExternalIdReques(); // \OpenAPI\Client\Model\PostSubOrganizationExternalIdReques

try {
    $result = $apiInstance->createSubOrganizationByExternalId($post_sub_organization_external_id_reques);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->createSubOrganizationByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_sub_organization_external_id_reques** | [**\OpenAPI\Client\Model\PostSubOrganizationExternalIdReques**](../Model/PostSubOrganizationExternalIdReques.md)|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOrganization()`

```php
getOrganization($content_id): \OpenAPI\Client\Model\OrganizationResponse
```

By content id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $result = $apiInstance->getOrganization($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->getOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOrganizationExternalIds()`

```php
getOrganizationExternalIds($page, $page_size): \OpenAPI\Client\Model\ExternalIdItem
```

Get external ids

Retrieves combinations of ExternalIds and ContentIds. The response is specific to the authenticated user identified by the bearer token, as ExternalIds are unique per user.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size

try {
    $result = $apiInstance->getOrganizationExternalIds($page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->getOrganizationExternalIds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |

### Return type

[**\OpenAPI\Client\Model\ExternalIdItem**](../Model/ExternalIdItem.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `organizationHierarchy()`

```php
organizationHierarchy($content_id): \OpenAPI\Client\Model\OrganizationHierarchyResponse
```

Get organization hierarchy tree

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $result = $apiInstance->organizationHierarchy($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->organizationHierarchy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationHierarchyResponse**](../Model/OrganizationHierarchyResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchOrganizations()`

```php
searchOrganizations($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $snapshot_at_timestamp, $language_versions, $language_versions_match, $business_ids, $organization_types): \OpenAPI\Client\Model\SearchOrganizationsResponse
```

Search organizations

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$area_type = 'area_type_example'; // string | Area type. \"LimitedArea\" enables the use of municipalities, regions and wellbeingServicesCounties filters.
$municipalities = array('municipalities_example'); // string[] | array, e.g. 091, 086
$regions = array('regions_example'); // string[] | array, e.g. 19
$wellbeing_services_counties = array('wellbeing_services_counties_example'); // string[] | array, e.g. 09
$municipalities_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$regions_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$wellbeing_services_counties_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$published_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$snapshot_at_timestamp = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Return the content as it was at the given time. Combine with `publishedAtOrAfter` to get the versions published in the window from `publishedAtOrAfter` (inclusive) to `snapshotAtTimestamp` (exclusive).
$language_versions = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\LanguageType()); // \OpenAPI\Client\Model\LanguageType[] | Array of language version keys. Language version keys: fi, sv, en, se, smn, sms.
$language_versions_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$business_ids = array('business_ids_example'); // string[]
$organization_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\OrganizationType()); // \OpenAPI\Client\Model\OrganizationType[]

try {
    $result = $apiInstance->searchOrganizations($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $snapshot_at_timestamp, $language_versions, $language_versions_match, $business_ids, $organization_types);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->searchOrganizations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **area_type** | **string**| Area type. \&quot;LimitedArea\&quot; enables the use of municipalities, regions and wellbeingServicesCounties filters. | [optional] |
| **municipalities** | [**string[]**](../Model/string.md)| array, e.g. 091, 086 | [optional] |
| **regions** | [**string[]**](../Model/string.md)| array, e.g. 19 | [optional] |
| **wellbeing_services_counties** | [**string[]**](../Model/string.md)| array, e.g. 09 | [optional] |
| **municipalities_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **regions_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **wellbeing_services_counties_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **published_at_or_after** | **\DateTime**|  | [optional] |
| **snapshot_at_timestamp** | **\DateTime**| Return the content as it was at the given time. Combine with &#x60;publishedAtOrAfter&#x60; to get the versions published in the window from &#x60;publishedAtOrAfter&#x60; (inclusive) to &#x60;snapshotAtTimestamp&#x60; (exclusive). | [optional] |
| **language_versions** | [**\OpenAPI\Client\Model\LanguageType[]**](../Model/\OpenAPI\Client\Model\LanguageType.md)| Array of language version keys. Language version keys: fi, sv, en, se, smn, sms. | [optional] |
| **language_versions_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **business_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **organization_types** | [**\OpenAPI\Client\Model\OrganizationType[]**](../Model/\OpenAPI\Client\Model\OrganizationType.md)|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\SearchOrganizationsResponse**](../Model/SearchOrganizationsResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateOrganization()`

```php
updateOrganization($content_id, $put_main_organization_request): \OpenAPI\Client\Model\OrganizationResponse
```

Update organization

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_main_organization_request = new \OpenAPI\Client\Model\PutMainOrganizationRequest(); // \OpenAPI\Client\Model\PutMainOrganizationRequest

try {
    $result = $apiInstance->updateOrganization($content_id, $put_main_organization_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->updateOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_main_organization_request** | [**\OpenAPI\Client\Model\PutMainOrganizationRequest**](../Model/PutMainOrganizationRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSubOrganization()`

```php
updateSubOrganization($content_id, $put_sub_organization_request): \OpenAPI\Client\Model\OrganizationResponse
```

Update sub organization

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_sub_organization_request = new \OpenAPI\Client\Model\PutSubOrganizationRequest(); // \OpenAPI\Client\Model\PutSubOrganizationRequest

try {
    $result = $apiInstance->updateSubOrganization($content_id, $put_sub_organization_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->updateSubOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_sub_organization_request** | [**\OpenAPI\Client\Model\PutSubOrganizationRequest**](../Model/PutSubOrganizationRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
