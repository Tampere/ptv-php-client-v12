# OpenAPI\Client\ConnectionApi

Connection joins [service](#tag/service) and [service channel](#tag/service-channel) together with many to many relationship.  This means that same service can be accessed via multiple channels and same channel can be used for accessing multiple services.  The channels that have &#x60;allowedConnectionType&#x60; set to &#x60;AllOrganizations&#x60; can be connected to any organizations&#39; services.

All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getConnection()**](ConnectionApi.md#getConnection) | **GET** /api/v12/connection/{serviceContentId}/{channelContentId} | By service and channel content id:s |
| [**searchConnections()**](ConnectionApi.md#searchConnections) | **GET** /api/v12/connection/search | Search Connections |


## `getConnection()`

```php
getConnection($service_content_id, $channel_content_id): \OpenAPI\Client\Model\ConnectionResponse
```

By service and channel content id:s

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$service_content_id = 'service_content_id_example'; // string
$channel_content_id = 'channel_content_id_example'; // string

try {
    $result = $apiInstance->getConnection($service_content_id, $channel_content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->getConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **service_content_id** | **string**|  | |
| **channel_content_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\ConnectionResponse**](../Model/ConnectionResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchConnections()`

```php
searchConnections($page, $page_size, $published_at_or_after, $service_content_ids, $channel_content_ids): \OpenAPI\Client\Model\ConnectionSearchResponse
```

Search Connections

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$published_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$service_content_ids = array('service_content_ids_example'); // string[]
$channel_content_ids = array('channel_content_ids_example'); // string[]

try {
    $result = $apiInstance->searchConnections($page, $page_size, $published_at_or_after, $service_content_ids, $channel_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->searchConnections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **published_at_or_after** | **\DateTime**|  | [optional] |
| **service_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **channel_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\ConnectionSearchResponse**](../Model/ConnectionSearchResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
