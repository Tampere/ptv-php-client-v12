# ServiceCollectionSearchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** | Pagination page | [default to 1]
**page_size** | **int** | Pagination page size | [default to 100]
**organization_content_ids** | **string[]** | Filter by comma separated list of [organization](#tag/organization) content id:s | [optional]
**published_at_or_after** | **\DateTime** | string, e.g. 2025-09-22T07:32:52.026Z | [optional]
**snapshot_at_timestamp** | **\DateTime** | Return the content as it was at the given time. Combine with &#x60;publishedAtOrAfter&#x60; to get the versions published in the window from &#x60;publishedAtOrAfter&#x60; (inclusive) to &#x60;snapshotAtTimestamp&#x60; (exclusive). | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
