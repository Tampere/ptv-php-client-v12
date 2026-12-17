# ServiceLocationStreetAddressRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**street_name** | [**\OpenAPI\Client\Model\StreetAddressRequestStreetName**](StreetAddressRequestStreetName.md) |  |
**address_detail** | **string** |  |
**postal_code** | **string** |  |
**municipality_code** | **string** | Municipality code, e.g. 091. The postal code must belong to this municipality. |
**coordinates** | [**\OpenAPI\Client\Model\CoordinateRequest**](CoordinateRequest.md) |  |
**additional_information** | [**\OpenAPI\Client\Model\WeeklyDateRangeServiceHourRequestAdditionalInformation**](WeeklyDateRangeServiceHourRequestAdditionalInformation.md) |  |
**use_accessibility_register** | **bool** | Whether the address uses the accessibility register. Only one street address of a channel can use it, and it needs a User or NLS coordinate. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
