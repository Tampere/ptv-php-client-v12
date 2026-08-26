# OpenAPI\Client\OrganizationApi

An organisation is used as background information explaining which organisation is responsible for a service or a service channel or for providing a service. Each [service](#tag/service) and [service channel](#tag/service-channel) belongs to an organization.

All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archivedOrganizations()**](OrganizationApi.md#archivedOrganizations) | **GET** /api/v12/organization/archived | Get archived organizations |
| [**getOrganization()**](OrganizationApi.md#getOrganization) | **GET** /api/v12/organization/{contentId} | By content id |
| [**organizationHierarchy()**](OrganizationApi.md#organizationHierarchy) | **GET** /api/v12/organization/hierarchy/{contentId} | Get organization hierarchy tree |
| [**searchOrganizations()**](OrganizationApi.md#searchOrganizations) | **GET** /api/v12/organization/search | Search organizations |


## `archivedOrganizations()`

```php
archivedOrganizations($page, $page_size, $archived_at_or_after): \OpenAPI\Client\Model\ArchivedEntitiesResponse
```

Get archived organizations

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$archived_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->archivedOrganizations($page, $page_size, $archived_at_or_after);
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

### Return type

[**\OpenAPI\Client\Model\ArchivedEntitiesResponse**](../Model/ArchivedEntitiesResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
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



$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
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

No authorization required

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



$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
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

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchOrganizations()`

```php
searchOrganizations($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $business_ids, $organization_types): \OpenAPI\Client\Model\SearchOrganizationsResponse
```

Search organizations

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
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
$business_ids = array('business_ids_example'); // string[]
$organization_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\OrganizationType()); // \OpenAPI\Client\Model\OrganizationType[]

try {
    $result = $apiInstance->searchOrganizations($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $business_ids, $organization_types);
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
| **business_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **organization_types** | [**\OpenAPI\Client\Model\OrganizationType[]**](../Model/\OpenAPI\Client\Model\OrganizationType.md)|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\SearchOrganizationsResponse**](../Model/SearchOrganizationsResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
