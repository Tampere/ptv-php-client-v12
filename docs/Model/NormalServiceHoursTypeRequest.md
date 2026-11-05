# NormalServiceHoursTypeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  |
**opening_status** | [**\OpenAPI\Client\Model\OpeningStatusType**](OpeningStatusType.md) |  |
**heading** | [**\OpenAPI\Client\Model\WeeklyDateRangeServiceHourRequestHeading**](WeeklyDateRangeServiceHourRequestHeading.md) |  |
**additional_information** | [**\OpenAPI\Client\Model\WeeklyDateRangeServiceHourRequestAdditionalInformation**](WeeklyDateRangeServiceHourRequestAdditionalInformation.md) |  |
**weekly_hours** | [**\OpenAPI\Client\Model\PartialExceptionalWeekRequest**](PartialExceptionalWeekRequest.md) |  |
**from_date** | **\DateTime** | Date in ISO 8601 format YYYY-MM-DD e.g. 2026-01-15 |
**to_date** | **\DateTime** | Date in ISO 8601 format YYYY-MM-DD e.g. 2026-01-15 |
**from_time** | **string** | Time in ISO 8601 format hh:mm e.g. 17:59. 24:00 is allowed as end of day. |
**to_time** | **string** | Time in ISO 8601 format hh:mm e.g. 17:59. 24:00 is allowed as end of day. |
**from_day** | [**\OpenAPI\Client\Model\WeekdayNamesType**](WeekdayNamesType.md) |  |
**to_day** | [**\OpenAPI\Client\Model\WeekdayNamesType**](WeekdayNamesType.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
