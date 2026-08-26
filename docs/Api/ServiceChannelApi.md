# OpenAPI\Client\ServiceChannelApi



All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archivedChannels()**](ServiceChannelApi.md#archivedChannels) | **GET** /api/v12/service-channel/archived | Get archived service channels |
| [**getChannel()**](ServiceChannelApi.md#getChannel) | **GET** /api/v12/service-channel/{contentId} | Service channel by content id |
| [**searchChannels()**](ServiceChannelApi.md#searchChannels) | **GET** /api/v12/service-channel/search | Search service channels |


## `archivedChannels()`

```php
archivedChannels($page, $page_size, $archived_at_or_after): \OpenAPI\Client\Model\ArchivedEntitiesResponse
```

Get archived service channels

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$archived_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->archivedChannels($page, $page_size, $archived_at_or_after);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->archivedChannels: ', $e->getMessage(), PHP_EOL;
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

## `getChannel()`

```php
getChannel($content_id): \OpenAPI\Client\Model\ChannelResponse
```

Service channel by content id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$content_id = 'content_id_example'; // string

try {
    $result = $apiInstance->getChannel($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->getChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\ChannelResponse**](../Model/ChannelResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchChannels()`

```php
searchChannels($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $organization_content_ids, $service_collection_content_id, $channel_types): \OpenAPI\Client\Model\ChannelSearchResponse
```

Search service channels

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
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
$organization_content_ids = array('organization_content_ids_example'); // string[] | Filter by comma separated list of [organization](#tag/organization) content id:s
$service_collection_content_id = 'service_collection_content_id_example'; // string
$channel_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\ChannelType()); // \OpenAPI\Client\Model\ChannelType[] | Search by channel types

try {
    $result = $apiInstance->searchChannels($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $organization_content_ids, $service_collection_content_id, $channel_types);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->searchChannels: ', $e->getMessage(), PHP_EOL;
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
| **organization_content_ids** | [**string[]**](../Model/string.md)| Filter by comma separated list of [organization](#tag/organization) content id:s | [optional] |
| **service_collection_content_id** | **string**|  | [optional] |
| **channel_types** | [**\OpenAPI\Client\Model\ChannelType[]**](../Model/\OpenAPI\Client\Model\ChannelType.md)| Search by channel types | [optional] |

### Return type

[**\OpenAPI\Client\Model\ChannelSearchResponse**](../Model/ChannelSearchResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
