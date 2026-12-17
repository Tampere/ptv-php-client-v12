# OpenAPI\Client\ConnectionApi

Connection joins [service](#tag/service) and [service channel](#tag/service-channel) together with many to many relationship.  This means that same service can be accessed via multiple channels and same channel can be used for accessing multiple services.  The channels that have &#x60;allowedConnectionType&#x60; set to &#x60;AllOrganizations&#x60; can be connected to any organizations&#39; services.

All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archiveConnection()**](ConnectionApi.md#archiveConnection) | **DELETE** /api/v12/connection/service/{serviceContentId}/channel/{serviceChannelContentId} | Archive connection |
| [**archivedConnections()**](ConnectionApi.md#archivedConnections) | **GET** /api/v12/connection/archived | Get archived connections |
| [**createConnection()**](ConnectionApi.md#createConnection) | **POST** /api/v12/connection | Create connection |
| [**getConnection()**](ConnectionApi.md#getConnection) | **GET** /api/v12/connection/{serviceContentId}/{serviceChannelContentId} | By service and channel content id:s |
| [**searchConnections()**](ConnectionApi.md#searchConnections) | **GET** /api/v12/connection/search | Search Connections |
| [**updateConnection()**](ConnectionApi.md#updateConnection) | **PUT** /api/v12/connection/service/{serviceContentId}/channel/{serviceChannelContentId} | Update connection |


## `archiveConnection()`

```php
archiveConnection($service_content_id, $service_channel_content_id)
```

Archive connection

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


$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$service_content_id = 'service_content_id_example'; // string
$service_channel_content_id = 'service_channel_content_id_example'; // string

try {
    $apiInstance->archiveConnection($service_content_id, $service_channel_content_id);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->archiveConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **service_content_id** | **string**|  | |
| **service_channel_content_id** | **string**|  | |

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

## `archivedConnections()`

```php
archivedConnections($page, $page_size, $archived_at_or_after, $organization_content_ids): \OpenAPI\Client\Model\ArchivedConnectionsResponse
```

Get archived connections

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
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
    $result = $apiInstance->archivedConnections($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->archivedConnections: ', $e->getMessage(), PHP_EOL;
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

[**\OpenAPI\Client\Model\ArchivedConnectionsResponse**](../Model/ArchivedConnectionsResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createConnection()`

```php
createConnection($post_connection_request): \OpenAPI\Client\Model\ConnectionResponse
```

Create connection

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


$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_connection_request = new \OpenAPI\Client\Model\PostConnectionRequest(); // \OpenAPI\Client\Model\PostConnectionRequest

try {
    $result = $apiInstance->createConnection($post_connection_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->createConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_connection_request** | [**\OpenAPI\Client\Model\PostConnectionRequest**](../Model/PostConnectionRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ConnectionResponse**](../Model/ConnectionResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getConnection()`

```php
getConnection($service_content_id, $service_channel_content_id): \OpenAPI\Client\Model\ConnectionResponse
```

By service and channel content id:s

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$service_content_id = 'service_content_id_example'; // string
$service_channel_content_id = 'service_channel_content_id_example'; // string

try {
    $result = $apiInstance->getConnection($service_content_id, $service_channel_content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->getConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **service_content_id** | **string**|  | |
| **service_channel_content_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\ConnectionResponse**](../Model/ConnectionResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchConnections()`

```php
searchConnections($page, $page_size, $published_at_or_after, $snapshot_at_timestamp, $service_content_ids, $service_channel_content_ids, $service_organization_content_ids, $service_channel_organization_content_ids, $service_types, $service_channel_types): \OpenAPI\Client\Model\ConnectionSearchResponse
```

Search Connections

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$published_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$snapshot_at_timestamp = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Return the content as it was at the given time. Combine with `publishedAtOrAfter` to get the versions published in the window from `publishedAtOrAfter` (inclusive) to `snapshotAtTimestamp` (exclusive).
$service_content_ids = array('service_content_ids_example'); // string[]
$service_channel_content_ids = array('service_channel_content_ids_example'); // string[]
$service_organization_content_ids = array('service_organization_content_ids_example'); // string[]
$service_channel_organization_content_ids = array('service_channel_organization_content_ids_example'); // string[]
$service_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\ServiceType()); // \OpenAPI\Client\Model\ServiceType[]
$service_channel_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\ChannelType()); // \OpenAPI\Client\Model\ChannelType[]

try {
    $result = $apiInstance->searchConnections($page, $page_size, $published_at_or_after, $snapshot_at_timestamp, $service_content_ids, $service_channel_content_ids, $service_organization_content_ids, $service_channel_organization_content_ids, $service_types, $service_channel_types);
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
| **snapshot_at_timestamp** | **\DateTime**| Return the content as it was at the given time. Combine with &#x60;publishedAtOrAfter&#x60; to get the versions published in the window from &#x60;publishedAtOrAfter&#x60; (inclusive) to &#x60;snapshotAtTimestamp&#x60; (exclusive). | [optional] |
| **service_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_channel_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_organization_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_channel_organization_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_types** | [**\OpenAPI\Client\Model\ServiceType[]**](../Model/\OpenAPI\Client\Model\ServiceType.md)|  | [optional] |
| **service_channel_types** | [**\OpenAPI\Client\Model\ChannelType[]**](../Model/\OpenAPI\Client\Model\ChannelType.md)|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\ConnectionSearchResponse**](../Model/ConnectionSearchResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateConnection()`

```php
updateConnection($service_content_id, $service_channel_content_id, $put_connection_request): \OpenAPI\Client\Model\ConnectionResponse
```

Update connection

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


$apiInstance = new OpenAPI\Client\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$service_content_id = 'service_content_id_example'; // string
$service_channel_content_id = 'service_channel_content_id_example'; // string
$put_connection_request = new \OpenAPI\Client\Model\PutConnectionRequest(); // \OpenAPI\Client\Model\PutConnectionRequest

try {
    $result = $apiInstance->updateConnection($service_content_id, $service_channel_content_id, $put_connection_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->updateConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **service_content_id** | **string**|  | |
| **service_channel_content_id** | **string**|  | |
| **put_connection_request** | [**\OpenAPI\Client\Model\PutConnectionRequest**](../Model/PutConnectionRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ConnectionResponse**](../Model/ConnectionResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
