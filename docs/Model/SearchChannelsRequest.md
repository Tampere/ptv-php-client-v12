# SearchChannelsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** | Pagination page | [default to 1]
**page_size** | **int** | Pagination page size | [default to 100]
**area_type** | **string** | Area type. \&quot;LimitedArea\&quot; enables the use of municipalities, regions and wellbeingServicesCounties filters. | [optional]
**municipalities** | **string[]** | array, e.g. 091, 086 | [optional]
**regions** | **string[]** | array, e.g. 19 | [optional]
**wellbeing_services_counties** | **string[]** | array, e.g. 09 | [optional]
**municipalities_match** | [**\OpenAPI\Client\Model\MatchType**](MatchType.md) |  | [optional]
**regions_match** | [**\OpenAPI\Client\Model\MatchType**](MatchType.md) |  | [optional]
**wellbeing_services_counties_match** | [**\OpenAPI\Client\Model\MatchType**](MatchType.md) |  | [optional]
**published_at_or_after** | **\DateTime** | string, e.g. 2025-09-22T07:32:52.026Z | [optional]
**snapshot_at_timestamp** | **\DateTime** | Return the content as it was at the given time. Combine with &#x60;publishedAtOrAfter&#x60; to get the versions published in the window from &#x60;publishedAtOrAfter&#x60; (inclusive) to &#x60;snapshotAtTimestamp&#x60; (exclusive). | [optional]
**organization_content_ids** | **string[]** | Filter by comma separated list of [organization](#tag/organization) content id:s | [optional]
**service_collection_content_id** | **string** | Content id type | [optional]
**language_versions** | [**\OpenAPI\Client\Model\LanguageType[]**](LanguageType.md) | Array of language version keys. Language version keys: fi, sv, en, se, smn, sms. | [optional]
**language_versions_match** | [**\OpenAPI\Client\Model\MatchType**](MatchType.md) |  | [optional]
**channel_types** | [**\OpenAPI\Client\Model\ChannelType[]**](ChannelType.md) | Search by channel types | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
