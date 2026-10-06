# OpenAPI\Client\ServiceChannelApi



All URIs are relative to https://api-gw.palvelutietovaranto.trn.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archivPhoneChannel()**](ServiceChannelApi.md#archivPhoneChannel) | **DELETE** /api/v12/service-channel/telephone/{contentId} | Archive phone channel |
| [**archiveEServiceChannel()**](ServiceChannelApi.md#archiveEServiceChannel) | **DELETE** /api/v12/service-channel/eservice/{contentId} | Archive e-service channel |
| [**archivePrintableFormChannel()**](ServiceChannelApi.md#archivePrintableFormChannel) | **DELETE** /api/v12/service-channel/printable-form/{contentId} | Archive printable form channel |
| [**archiveServiceLocationChannel()**](ServiceChannelApi.md#archiveServiceLocationChannel) | **DELETE** /api/v12/service-channel/service-location/{contentId} | Archive service location channel |
| [**archiveWebPageChannel()**](ServiceChannelApi.md#archiveWebPageChannel) | **DELETE** /api/v12/service-channel/web-page/{contentId} | Archive web page channel |
| [**archivedChannels()**](ServiceChannelApi.md#archivedChannels) | **GET** /api/v12/service-channel/archived | Get archived service channels |
| [**createEServiceChannel()**](ServiceChannelApi.md#createEServiceChannel) | **POST** /api/v12/service-channel/eservice | Create e-service channel |
| [**createEServiceChannelByExternalId()**](ServiceChannelApi.md#createEServiceChannelByExternalId) | **POST** /api/v12/service-channel/eservice/external-id | Create e-service channel by external id |
| [**createPrintableFormChannel()**](ServiceChannelApi.md#createPrintableFormChannel) | **POST** /api/v12/service-channel/printable-form | Create printable form channel |
| [**createPrintableFormChannelByExternalId()**](ServiceChannelApi.md#createPrintableFormChannelByExternalId) | **POST** /api/v12/service-channel/printable-form/external-id | Create printable form channel by external id |
| [**createServiceLocationChannel()**](ServiceChannelApi.md#createServiceLocationChannel) | **POST** /api/v12/service-channel/service-location | Create service location channel |
| [**createServiceLocationChannelExternalId()**](ServiceChannelApi.md#createServiceLocationChannelExternalId) | **POST** /api/v12/service-channel/service-location/external-id | Create service location channel by external id |
| [**createTelephoneServiceChannel()**](ServiceChannelApi.md#createTelephoneServiceChannel) | **POST** /api/v12/service-channel/telephone | Create telephone service channel |
| [**createTelephoneServiceChannelByExternalId()**](ServiceChannelApi.md#createTelephoneServiceChannelByExternalId) | **POST** /api/v12/service-channel/telephone/external-id | Create telephone service channel by external id |
| [**createWebPageChannel()**](ServiceChannelApi.md#createWebPageChannel) | **POST** /api/v12/service-channel/web-page | Create web page channel |
| [**createWebPageChannelByExternalId()**](ServiceChannelApi.md#createWebPageChannelByExternalId) | **POST** /api/v12/service-channel/web-page/external-id | Create web page channel by external id |
| [**getChannel()**](ServiceChannelApi.md#getChannel) | **GET** /api/v12/service-channel/{contentId} | Service channel by content id |
| [**getServiceChannelExternalIds()**](ServiceChannelApi.md#getServiceChannelExternalIds) | **GET** /api/v12/service-channel/external-ids | Get external ids |
| [**searchChannels()**](ServiceChannelApi.md#searchChannels) | **GET** /api/v12/service-channel/search | Search service channels |
| [**updateEServiceChannel()**](ServiceChannelApi.md#updateEServiceChannel) | **PUT** /api/v12/service-channel/eservice/{contentId} | Update e-service channel |
| [**updatePhoneChannel()**](ServiceChannelApi.md#updatePhoneChannel) | **PUT** /api/v12/service-channel/telephone/{contentId} | Update phone channel |
| [**updatePrintableFormChannel()**](ServiceChannelApi.md#updatePrintableFormChannel) | **PUT** /api/v12/service-channel/printable-form/{contentId} | Update printable form channel |
| [**updateServiceLocationChannel()**](ServiceChannelApi.md#updateServiceLocationChannel) | **PUT** /api/v12/service-channel/service-location/{contentId} | Update service location channel |
| [**updateWebPageChannel()**](ServiceChannelApi.md#updateWebPageChannel) | **PUT** /api/v12/service-channel/web-page/{contentId} | Update web page channel |


## `archivPhoneChannel()`

```php
archivPhoneChannel($content_id)
```

Archive phone channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archivPhoneChannel($content_id);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->archivPhoneChannel: ', $e->getMessage(), PHP_EOL;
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

## `archiveEServiceChannel()`

```php
archiveEServiceChannel($content_id)
```

Archive e-service channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archiveEServiceChannel($content_id);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->archiveEServiceChannel: ', $e->getMessage(), PHP_EOL;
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

## `archivePrintableFormChannel()`

```php
archivePrintableFormChannel($content_id)
```

Archive printable form channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archivePrintableFormChannel($content_id);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->archivePrintableFormChannel: ', $e->getMessage(), PHP_EOL;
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

## `archiveServiceLocationChannel()`

```php
archiveServiceLocationChannel($content_id)
```

Archive service location channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archiveServiceLocationChannel($content_id);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->archiveServiceLocationChannel: ', $e->getMessage(), PHP_EOL;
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

## `archiveWebPageChannel()`

```php
archiveWebPageChannel($content_id)
```

Archive web page channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $apiInstance->archiveWebPageChannel($content_id);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->archiveWebPageChannel: ', $e->getMessage(), PHP_EOL;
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

## `archivedChannels()`

```php
archivedChannels($page, $page_size, $archived_at_or_after, $organization_content_ids): \OpenAPI\Client\Model\ArchivedEntitiesResponse
```

Get archived service channels

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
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
    $result = $apiInstance->archivedChannels($page, $page_size, $archived_at_or_after, $organization_content_ids);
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

## `createEServiceChannel()`

```php
createEServiceChannel($post_e_service_channel_request): \OpenAPI\Client\Model\EServiceChannelResponse
```

Create e-service channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_e_service_channel_request = new \OpenAPI\Client\Model\PostEServiceChannelRequest(); // \OpenAPI\Client\Model\PostEServiceChannelRequest

try {
    $result = $apiInstance->createEServiceChannel($post_e_service_channel_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createEServiceChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_e_service_channel_request** | [**\OpenAPI\Client\Model\PostEServiceChannelRequest**](../Model/PostEServiceChannelRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\EServiceChannelResponse**](../Model/EServiceChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createEServiceChannelByExternalId()`

```php
createEServiceChannelByExternalId($post_e_service_channel_external_id_request): \OpenAPI\Client\Model\EServiceChannelResponse
```

Create e-service channel by external id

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_e_service_channel_external_id_request = new \OpenAPI\Client\Model\PostEServiceChannelExternalIdRequest(); // \OpenAPI\Client\Model\PostEServiceChannelExternalIdRequest

try {
    $result = $apiInstance->createEServiceChannelByExternalId($post_e_service_channel_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createEServiceChannelByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_e_service_channel_external_id_request** | [**\OpenAPI\Client\Model\PostEServiceChannelExternalIdRequest**](../Model/PostEServiceChannelExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\EServiceChannelResponse**](../Model/EServiceChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createPrintableFormChannel()`

```php
createPrintableFormChannel($post_printable_form_channel_request): \OpenAPI\Client\Model\PrintableFormChannelResponse
```

Create printable form channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_printable_form_channel_request = new \OpenAPI\Client\Model\PostPrintableFormChannelRequest(); // \OpenAPI\Client\Model\PostPrintableFormChannelRequest

try {
    $result = $apiInstance->createPrintableFormChannel($post_printable_form_channel_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createPrintableFormChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_printable_form_channel_request** | [**\OpenAPI\Client\Model\PostPrintableFormChannelRequest**](../Model/PostPrintableFormChannelRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PrintableFormChannelResponse**](../Model/PrintableFormChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createPrintableFormChannelByExternalId()`

```php
createPrintableFormChannelByExternalId($post_printable_form_channel_external_id_request): \OpenAPI\Client\Model\PrintableFormChannelResponse
```

Create printable form channel by external id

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_printable_form_channel_external_id_request = new \OpenAPI\Client\Model\PostPrintableFormChannelExternalIdRequest(); // \OpenAPI\Client\Model\PostPrintableFormChannelExternalIdRequest

try {
    $result = $apiInstance->createPrintableFormChannelByExternalId($post_printable_form_channel_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createPrintableFormChannelByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_printable_form_channel_external_id_request** | [**\OpenAPI\Client\Model\PostPrintableFormChannelExternalIdRequest**](../Model/PostPrintableFormChannelExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PrintableFormChannelResponse**](../Model/PrintableFormChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createServiceLocationChannel()`

```php
createServiceLocationChannel($post_service_location_channel_request): \OpenAPI\Client\Model\ServiceLocationChannelResponse
```

Create service location channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_service_location_channel_request = new \OpenAPI\Client\Model\PostServiceLocationChannelRequest(); // \OpenAPI\Client\Model\PostServiceLocationChannelRequest

try {
    $result = $apiInstance->createServiceLocationChannel($post_service_location_channel_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createServiceLocationChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_service_location_channel_request** | [**\OpenAPI\Client\Model\PostServiceLocationChannelRequest**](../Model/PostServiceLocationChannelRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceLocationChannelResponse**](../Model/ServiceLocationChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createServiceLocationChannelExternalId()`

```php
createServiceLocationChannelExternalId($post_service_location_channel_external_id_request): \OpenAPI\Client\Model\ServiceLocationChannelResponse
```

Create service location channel by external id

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_service_location_channel_external_id_request = new \OpenAPI\Client\Model\PostServiceLocationChannelExternalIdRequest(); // \OpenAPI\Client\Model\PostServiceLocationChannelExternalIdRequest

try {
    $result = $apiInstance->createServiceLocationChannelExternalId($post_service_location_channel_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createServiceLocationChannelExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_service_location_channel_external_id_request** | [**\OpenAPI\Client\Model\PostServiceLocationChannelExternalIdRequest**](../Model/PostServiceLocationChannelExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceLocationChannelResponse**](../Model/ServiceLocationChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createTelephoneServiceChannel()`

```php
createTelephoneServiceChannel($post_telephone_channel_request): \OpenAPI\Client\Model\PhoneChannelResponse
```

Create telephone service channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_telephone_channel_request = new \OpenAPI\Client\Model\PostTelephoneChannelRequest(); // \OpenAPI\Client\Model\PostTelephoneChannelRequest

try {
    $result = $apiInstance->createTelephoneServiceChannel($post_telephone_channel_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createTelephoneServiceChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_telephone_channel_request** | [**\OpenAPI\Client\Model\PostTelephoneChannelRequest**](../Model/PostTelephoneChannelRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PhoneChannelResponse**](../Model/PhoneChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createTelephoneServiceChannelByExternalId()`

```php
createTelephoneServiceChannelByExternalId($post_telephone_channel_external_id_request): \OpenAPI\Client\Model\PhoneChannelResponse
```

Create telephone service channel by external id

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_telephone_channel_external_id_request = new \OpenAPI\Client\Model\PostTelephoneChannelExternalIdRequest(); // \OpenAPI\Client\Model\PostTelephoneChannelExternalIdRequest

try {
    $result = $apiInstance->createTelephoneServiceChannelByExternalId($post_telephone_channel_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createTelephoneServiceChannelByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_telephone_channel_external_id_request** | [**\OpenAPI\Client\Model\PostTelephoneChannelExternalIdRequest**](../Model/PostTelephoneChannelExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PhoneChannelResponse**](../Model/PhoneChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createWebPageChannel()`

```php
createWebPageChannel($post_web_page_channel_request): \OpenAPI\Client\Model\WebPageChannelResponse
```

Create web page channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_web_page_channel_request = new \OpenAPI\Client\Model\PostWebPageChannelRequest(); // \OpenAPI\Client\Model\PostWebPageChannelRequest

try {
    $result = $apiInstance->createWebPageChannel($post_web_page_channel_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createWebPageChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_web_page_channel_request** | [**\OpenAPI\Client\Model\PostWebPageChannelRequest**](../Model/PostWebPageChannelRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WebPageChannelResponse**](../Model/WebPageChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createWebPageChannelByExternalId()`

```php
createWebPageChannelByExternalId($post_web_page_channel_external_id_request): \OpenAPI\Client\Model\WebPageChannelResponse
```

Create web page channel by external id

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_web_page_channel_external_id_request = new \OpenAPI\Client\Model\PostWebPageChannelExternalIdRequest(); // \OpenAPI\Client\Model\PostWebPageChannelExternalIdRequest

try {
    $result = $apiInstance->createWebPageChannelByExternalId($post_web_page_channel_external_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->createWebPageChannelByExternalId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_web_page_channel_external_id_request** | [**\OpenAPI\Client\Model\PostWebPageChannelExternalIdRequest**](../Model/PostWebPageChannelExternalIdRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WebPageChannelResponse**](../Model/WebPageChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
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


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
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

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getServiceChannelExternalIds()`

```php
getServiceChannelExternalIds($page, $page_size): \OpenAPI\Client\Model\ExternalIdItemSchema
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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size

try {
    $result = $apiInstance->getServiceChannelExternalIds($page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->getServiceChannelExternalIds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |

### Return type

[**\OpenAPI\Client\Model\ExternalIdItemSchema**](../Model/ExternalIdItemSchema.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchChannels()`

```php
searchChannels($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $organization_content_ids, $service_collection_content_id, $language_versions, $language_versions_match, $channel_types): \OpenAPI\Client\Model\ChannelSearchResponse
```

Search service channels

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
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
$organization_content_ids = array('organization_content_ids_example'); // string[] | Filter by comma separated list of [organization](#tag/organization) content id:s
$service_collection_content_id = 'service_collection_content_id_example'; // string
$language_versions = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\LanguageType()); // \OpenAPI\Client\Model\LanguageType[] | Array of language version keys. Language version keys: fi, sv, en, se, smn, sms.
$language_versions_match = new \OpenAPI\Client\Model\\OpenAPI\Client\Model\MatchType(); // \OpenAPI\Client\Model\MatchType
$channel_types = array(new \OpenAPI\Client\Model\\OpenAPI\Client\Model\ChannelType()); // \OpenAPI\Client\Model\ChannelType[] | Search by channel types

try {
    $result = $apiInstance->searchChannels($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $organization_content_ids, $service_collection_content_id, $language_versions, $language_versions_match, $channel_types);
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
| **language_versions** | [**\OpenAPI\Client\Model\LanguageType[]**](../Model/\OpenAPI\Client\Model\LanguageType.md)| Array of language version keys. Language version keys: fi, sv, en, se, smn, sms. | [optional] |
| **language_versions_match** | [**\OpenAPI\Client\Model\MatchType**](../Model/.md)|  | [optional] |
| **channel_types** | [**\OpenAPI\Client\Model\ChannelType[]**](../Model/\OpenAPI\Client\Model\ChannelType.md)| Search by channel types | [optional] |

### Return type

[**\OpenAPI\Client\Model\ChannelSearchResponse**](../Model/ChannelSearchResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateEServiceChannel()`

```php
updateEServiceChannel($content_id, $put_e_service_channel_request_schema): \OpenAPI\Client\Model\EServiceChannelResponse
```

Update e-service channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_e_service_channel_request_schema = new \OpenAPI\Client\Model\PutEServiceChannelRequestSchema(); // \OpenAPI\Client\Model\PutEServiceChannelRequestSchema

try {
    $result = $apiInstance->updateEServiceChannel($content_id, $put_e_service_channel_request_schema);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->updateEServiceChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_e_service_channel_request_schema** | [**\OpenAPI\Client\Model\PutEServiceChannelRequestSchema**](../Model/PutEServiceChannelRequestSchema.md)|  | |

### Return type

[**\OpenAPI\Client\Model\EServiceChannelResponse**](../Model/EServiceChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updatePhoneChannel()`

```php
updatePhoneChannel($content_id, $put_telephone_channel_request_schema): \OpenAPI\Client\Model\PhoneChannelResponse
```

Update phone channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_telephone_channel_request_schema = new \OpenAPI\Client\Model\PutTelephoneChannelRequestSchema(); // \OpenAPI\Client\Model\PutTelephoneChannelRequestSchema

try {
    $result = $apiInstance->updatePhoneChannel($content_id, $put_telephone_channel_request_schema);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->updatePhoneChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_telephone_channel_request_schema** | [**\OpenAPI\Client\Model\PutTelephoneChannelRequestSchema**](../Model/PutTelephoneChannelRequestSchema.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PhoneChannelResponse**](../Model/PhoneChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updatePrintableFormChannel()`

```php
updatePrintableFormChannel($content_id, $put_printable_form_channel_request_schema): \OpenAPI\Client\Model\PrintableFormChannelResponse
```

Update printable form channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_printable_form_channel_request_schema = new \OpenAPI\Client\Model\PutPrintableFormChannelRequestSchema(); // \OpenAPI\Client\Model\PutPrintableFormChannelRequestSchema

try {
    $result = $apiInstance->updatePrintableFormChannel($content_id, $put_printable_form_channel_request_schema);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->updatePrintableFormChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_printable_form_channel_request_schema** | [**\OpenAPI\Client\Model\PutPrintableFormChannelRequestSchema**](../Model/PutPrintableFormChannelRequestSchema.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PrintableFormChannelResponse**](../Model/PrintableFormChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateServiceLocationChannel()`

```php
updateServiceLocationChannel($content_id, $put_service_location_channel_request_schema): \OpenAPI\Client\Model\ServiceLocationChannelResponse
```

Update service location channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_service_location_channel_request_schema = new \OpenAPI\Client\Model\PutServiceLocationChannelRequestSchema(); // \OpenAPI\Client\Model\PutServiceLocationChannelRequestSchema

try {
    $result = $apiInstance->updateServiceLocationChannel($content_id, $put_service_location_channel_request_schema);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->updateServiceLocationChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_service_location_channel_request_schema** | [**\OpenAPI\Client\Model\PutServiceLocationChannelRequestSchema**](../Model/PutServiceLocationChannelRequestSchema.md)|  | |

### Return type

[**\OpenAPI\Client\Model\ServiceLocationChannelResponse**](../Model/ServiceLocationChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateWebPageChannel()`

```php
updateWebPageChannel($content_id, $put_web_page_channel_request): \OpenAPI\Client\Model\WebPageChannelResponse
```

Update web page channel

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


$apiInstance = new OpenAPI\Client\Api\ServiceChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string
$put_web_page_channel_request = new \OpenAPI\Client\Model\PutWebPageChannelRequest(); // \OpenAPI\Client\Model\PutWebPageChannelRequest

try {
    $result = $apiInstance->updateWebPageChannel($content_id, $put_web_page_channel_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ServiceChannelApi->updateWebPageChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |
| **put_web_page_channel_request** | [**\OpenAPI\Client\Model\PutWebPageChannelRequest**](../Model/PutWebPageChannelRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WebPageChannelResponse**](../Model/WebPageChannelResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth), [apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
