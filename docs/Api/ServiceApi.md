# OpenAPI\Client\ServiceApi

The service is the central concept of PTV.  The data of a service describes what kind of service the customer receives, for whom the service is intended and how the user can obtain the service.  Services are connected to service channels via [connections](#tag/connection).

All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archiveService()**](ServiceApi.md#archiveService) | **DELETE** /api/v12/service/{contentId} | Archive |
| [**archivedServices()**](ServiceApi.md#archivedServices) | **GET** /api/v12/service/archived | Get archived services |
| [**createByExternalId()**](ServiceApi.md#createByExternalId) | **POST** /api/v12/service/external-id | Create using external id |
| [**createService()**](ServiceApi.md#createService) | **POST** /api/v12/service | Create |
| [**getService()**](ServiceApi.md#getService) | **GET** /api/v12/service/{contentId} | By content id |
| [**getServiceExternalIds()**](ServiceApi.md#getServiceExternalIds) | **GET** /api/v12/service/external-ids | Get external ids |
| [**searchServices()**](ServiceApi.md#searchServices) | **GET** /api/v12/service/search | Search services |
| [**updateService()**](ServiceApi.md#updateService) | **PUT** /api/v12/service/{contentId} | Update |


## `archiveService()`

```php
archiveService($content_id)
```

Archive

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


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archiveService($content_id);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->archiveService: ', $e->getMessage(), PHP_EOL;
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

## `archivedServices()`

```php
archivedServices($page, $page_size, $archived_at_or_after, $organization_content_ids): \OpenAPI\Client\Model\ArchivedEntitiesResponse
```

Get archived services

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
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
    $result = $apiInstance->archivedServices($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->archivedServices: ', $e->getMessage(), PHP_EOL;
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

## `createByExternalId()`

```php
createByExternalId($service_external_id_request): \OpenAPI\Client\Model\ServiceResponse
```

Create using external id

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


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$service_external_id_request = new \OpenAPI\Client\Model\ServiceExternalIdRequest(); // \OpenAPI\Client\Model\ServiceExternalIdRequest

try {
    $result = $apiInstance->createByExternalId($service_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->createByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **service_external_id_request** | [**\OpenAPI\Client\Model\ServiceExternalIdRequest**](../Model/ServiceExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceResponse**](../Model/ServiceResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createService()`

```php
createService($post_service_request): \OpenAPI\Client\Model\ServiceResponse
```

Create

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


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_service_request = new \OpenAPI\Client\Model\PostServiceRequest(); // \OpenAPI\Client\Model\PostServiceRequest

try {
    $result = $apiInstance->createService($post_service_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->createService: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_service_request** | [**\OpenAPI\Client\Model\PostServiceRequest**](../Model/PostServiceRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceResponse**](../Model/ServiceResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getService()`

```php
getService($content_id): \OpenAPI\Client\Model\ServiceResponse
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


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $result = $apiInstance->getService($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->getService: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceResponse**](../Model/ServiceResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getServiceExternalIds()`

```php
getServiceExternalIds($page, $page_size): \OpenAPI\Client\Model\ExternalIdItem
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


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size

try {
    $result = $apiInstance->getServiceExternalIds($page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->getServiceExternalIds: ', $e->getMessage(), PHP_EOL;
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

## `searchServices()`

```php
searchServices($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $snapshot_at_timestamp, $organization_content_ids, $service_types, $industrial_classes, $industrial_classes_match, $ontology_terms, $ontology_terms_match, $service_classes, $service_classes_match, $target_groups, $target_groups_match, $service_collection_content_id, $language_versions, $language_versions_match): \OpenAPI\Client\Model\ServiceSearchResponse
```

Search services

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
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
$organization_content_ids = array('organization_content_ids_example'); // string[] | Filter by comma separated list of [organization](#tag/organization) content id:s
$service_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\ServiceType()); // \OpenAPI\Client\Model\ServiceType[] | Filter by comma separated list of service types
$industrial_classes = array('industrial_classes_example'); // string[] | array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35
$industrial_classes_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$ontology_terms = array('ontology_terms_example'); // string[] | array, e.g. http://www.yso.fi/onto/koko/p37040
$ontology_terms_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$service_classes = array('service_classes_example'); // string[] | array, e.g. P3.1
$service_classes_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$target_groups = array('target_groups_example'); // string[] | array, e.g. KR1.1
$target_groups_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$service_collection_content_id = 'service_collection_content_id_example'; // string
$language_versions = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\LanguageType()); // \OpenAPI\Client\Model\LanguageType[] | Array of language version keys. Language version keys: fi, sv, en, se, smn, sms.
$language_versions_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType

try {
    $result = $apiInstance->searchServices($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $snapshot_at_timestamp, $organization_content_ids, $service_types, $industrial_classes, $industrial_classes_match, $ontology_terms, $ontology_terms_match, $service_classes, $service_classes_match, $target_groups, $target_groups_match, $service_collection_content_id, $language_versions, $language_versions_match);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->searchServices: ', $e->getMessage(), PHP_EOL;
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
| **organization_content_ids** | [**string[]**](../Model/string.md)| Filter by comma separated list of [organization](#tag/organization) content id:s | [optional] |
| **service_types** | [**\OpenAPI\Client\Model\ServiceType[]**](../Model/\OpenAPI\Client\Model\ServiceType.md)| Filter by comma separated list of service types | [optional] |
| **industrial_classes** | [**string[]**](../Model/string.md)| array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35 | [optional] |
| **industrial_classes_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **ontology_terms** | [**string[]**](../Model/string.md)| array, e.g. http://www.yso.fi/onto/koko/p37040 | [optional] |
| **ontology_terms_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **service_classes** | [**string[]**](../Model/string.md)| array, e.g. P3.1 | [optional] |
| **service_classes_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **target_groups** | [**string[]**](../Model/string.md)| array, e.g. KR1.1 | [optional] |
| **target_groups_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **service_collection_content_id** | **string**|  | [optional] |
| **language_versions** | [**\OpenAPI\Client\Model\LanguageType[]**](../Model/\OpenAPI\Client\Model\LanguageType.md)| Array of language version keys. Language version keys: fi, sv, en, se, smn, sms. | [optional] |
| **language_versions_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\ServiceSearchResponse**](../Model/ServiceSearchResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateService()`

```php
updateService($content_id, $put_service_request): \OpenAPI\Client\Model\ServiceResponse
```

Update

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


$apiInstance = new OpenAPI\Client\Api\ServiceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_service_request = new \OpenAPI\Client\Model\PutServiceRequest(); // \OpenAPI\Client\Model\PutServiceRequest

try {
    $result = $apiInstance->updateService($content_id, $put_service_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceApi->updateService: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_service_request** | [**\OpenAPI\Client\Model\PutServiceRequest**](../Model/PutServiceRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceResponse**](../Model/ServiceResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
